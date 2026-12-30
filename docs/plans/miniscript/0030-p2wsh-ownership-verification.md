# 0030 — P2WSH ownership and commitment verification

## Objective

Implement strict ownership checks for descriptor/miniscript P2WSH inputs before signing:

1. witness-script hash commits to prevout scriptPubKey,
2. key origin/path matches wallet seed,
3. derived pubkey matches script key,
4. failures are explicit and fail-closed.

---

## Why this milestone exists

Today, signer ownership checks are tailored to P2WPKH/P2TR metadata patterns.

For miniscript P2WSH we must prove:

- this exact script is being spent,
- this wallet controls keys required for branch satisfaction,
- metadata is not lying about derivation.

---

## New module

Create `wallet/src/miniscript_ownership.rs`.

### Core API

```text
verify_input_ownership(
  wallet: &WalletSession,
  psbt: &Psbt,
  input_index: usize,
  policy: &PolicyModel,
) -> Result<InputOwnership, WalletError>
```

`InputOwnership` minimum fields:

- `is_owned: bool`
- `owned_keys: Vec<OwnedKeyMatch>`
- `witness_script: ScriptBuf`
- `p2wsh_hash_verified: bool`
- `branch_candidates: Vec<branch_id>` // from policy + available owned keys
- `sequence_value: u32`

`OwnedKeyMatch` fields:

- policy key reference
- origin fingerprint/path from PSBT
- derived pubkey from wallet
- pubkey in script
- matched bool

---

## Verification algorithm

For each input under consideration:

1. Extract prevout:
   - prefer `witness_utxo`, fallback `non_witness_utxo` resolved by outpoint.
   - if unavailable -> `MissingPrevout`.
2. Extract `witness_script` from PSBT input.
   - if missing -> not signable for P2WSH path.
3. Compute `sha256(witness_script)`.
4. Build expected `script_pubkey = OP_0 <32-byte-hash>`.
5. Require exact equality with prevout scriptPubKey.
   - else return dedicated error (`DescriptorPolicyMismatch` or new `ScriptHashMismatch`).
6. Parse witness script with `analyze_witness_script` (from 0020) and compare normalized policy with wallet descriptor policy.
   - if mismatch -> reject.
7. For each policy key:
   - find corresponding PSBT derivation/origin entry.
   - require fingerprint match to wallet master fingerprint (or accepted FROST model if applicable).
   - derive child pubkey from seed/passphrase using provided path.
   - require exact pubkey equality with script key.
8. Record owned keys; if none owned -> input skipped (not an error) unless this wallet claims full ownership mode.

Sequence/timelock precheck (metadata only here):

- record `txin.sequence`; detailed lock-time enforcement occurs in 0040/0050.

---

## Integration points

### `wallet/src/sign.rs`

Before any miniscript signing:

- call ownership verifier,
- require `p2wsh_hash_verified == true`,
- require matched keys for selected branch.

### `wallet/src/review.rs`

Add ownership-driven warnings:

- missing witness script,
- script hash mismatch,
- key origin mismatch,
- unsupported descriptor mismatch.

Map warnings to new `ReviewWarning` variants (add them in `lib.rs`).

---

## Data-model additions

In `wallet/src/lib.rs`:

- extend `ReviewWarning` with miniscript/P2WSH-specific warnings, e.g.:
  - `ScriptHashMismatch`
  - `MissingWitnessScript`
  - `KeyOriginMismatch`
  - `PolicyUnsupported`
- add errors where needed:
  - `ScriptHashMismatch`
  - `OwnershipMismatch`

Keep warning-vs-error distinction explicit:

- review may warn,
- strict signing policy rejects any warning before signing.

---

## Tests

Add focused tests (likely in `wallet/src/lib.rs` test module first):

1. `p2wsh_hash_matches_prevout_ok`
2. `p2wsh_hash_mismatch_rejected`
3. `missing_witness_script_warns_or_rejects`
4. `wrong_fingerprint_rejected`
5. `wrong_derivation_path_rejected`
6. `derived_pubkey_mismatch_rejected`
7. `foreign_input_is_skipped_not_signed`

Each test fixture must be minimal and deterministic.

---

## Security notes

- Never trust PSBT derivation metadata unless re-derived from seed and matched.
- Never sign only because key fingerprint matches; full path + key bytes must match.
- Never treat witness script as trusted until hash commitment to prevout is proven.

---

## Implementation checklist

### Module setup

- [ ] Create `wallet/src/miniscript_ownership.rs`.
- [ ] Define `InputOwnership`, `OwnedKeyMatch` types.
- [ ] Export `verify_input_ownership` via `wallet/src/lib.rs`.

### Verification algorithm

- [ ] Extract prevout (`witness_utxo` preferred, fallback `non_witness_utxo`); return `MissingPrevout` if unavailable.
- [ ] Extract `witness_script` from PSBT input; treat missing as not-signable for P2WSH.
- [ ] Compute `sha256(witness_script)` and require exact match to prevout `script_pubkey`.
- [ ] Parse witness script via `analyze_witness_script` (0020) and compare policy to wallet descriptor.
- [ ] For each policy key: match PSBT origin fingerprint to wallet master fingerprint.
- [ ] Re-derive child pubkey from seed/passphrase using PSBT-supplied path.
- [ ] Require exact pubkey equality with key in script.
- [ ] Record owned keys; if none owned, skip input (not an error).
- [ ] Record `txin.sequence` for planner consumption (0040).

### Data model additions

- [ ] Add `ReviewWarning` variants: `ScriptHashMismatch`, `MissingWitnessScript`, `KeyOriginMismatch`, `PolicyUnsupported`.
- [ ] Add `WalletError` variants: `ScriptHashMismatch`, `OwnershipMismatch`.
- [ ] Wire new warnings into `wallet/src/review.rs`.
- [ ] Integrate ownership checks into review/sign preconditions in `wallet/src/sign.rs`.

### Tests

- [ ] `p2wsh_hash_matches_prevout_ok`
- [ ] `p2wsh_hash_mismatch_rejected`
- [ ] `missing_witness_script_warns_or_rejects`
- [ ] `wrong_fingerprint_rejected`
- [ ] `wrong_derivation_path_rejected`
- [ ] `derived_pubkey_mismatch_rejected`
- [ ] `foreign_input_is_skipped_not_signed`

---

## Acceptance criteria

- [ ] P2WSH script hash commitment is enforced before signing.
- [ ] Ownership checks are seed-derived and exact-key matched.
- [ ] Rich ownership diagnostics are available to review/sign stages.
- [ ] Negative tests cover script hash/path/fingerprint/pubkey mismatch cases.
- [ ] **`ReviewWarning` rendering gate**: new warning variants added in this milestone must be rendered by the UI before merging, or this milestone must explicitly coordinate with 0060 to activate rendering simultaneously (see `0000-roadmap.md` global constraints, `ReviewWarning` rendering gap).
- [ ] `cargo fmt --all` and `cargo clippy` clean.
- [ ] `just test` passes.

---

## Agent execution rules

When executing this milestone, the agent **must**:

1. Tick every finished item in the "Implementation checklist" and "Acceptance criteria" sections above as work is committed.
2. Run `just size` and document delta if any new types meaningfully grow BSS.
3. Update `docs/plans/miniscript/0090-implementation-checklist.md` in the same commit that completes the relevant work — tick every item that is now done, including tests and exit criteria.
4. If implementation differs from this plan, add a `> Plan drift: <reason>` blockquote in the relevant section of **this file** in the same commit.
5. Do not widen the `pub` surface of internal helpers unless this plan explicitly requires it.
6. All new code in `wallet/` must compile `no_std`; verify with `just check-embedded` before marking complete.
