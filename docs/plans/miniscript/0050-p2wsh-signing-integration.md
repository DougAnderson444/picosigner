# 0050 — P2WSH ECDSA signing integration

## Objective

Integrate miniscript planner + ownership verifier into `WalletSession::sign` so supported P2WSH miniscript inputs can be signed safely and deterministically.

---

## Why this milestone exists

By now we have:

- descriptor/policy parser,
- ownership verification,
- satisfaction planner.

This milestone wires them into the signer and ensures signature hashes/signatures/witness placement follow consensus rules and project security rules.

---

## Files to modify

- `wallet/src/sign.rs` (primary)
- `wallet/src/lib.rs` (errors/types if needed)
- `wallet/src/review.rs` (if sign-time validation requires mirrored warning logic)

---

## Signing path design

Add a miniscript/P2WSH branch **without regressing existing P2WPKH or Taproot flows**.

Recommended structure in `sign_with_rust_bitcoin` loop:

1. legacy non-taproot single-key path (existing)
2. taproot path (existing)
3. new descriptor/miniscript P2WSH path

If `WalletSession` is custom descriptor policy and input is P2WSH candidate:

- run ownership verification (0030)
- run satisfaction planner (0040)
- compute BIP143-compatible segwit v0 script hash for witness script spend
- sign each required owned key
- insert signatures into PSBT `partial_sigs`
- optionally build/finalize witness only when policy requires and library behavior is deterministic

Default for v1:

- fill `partial_sigs`; leave finalizer responsibility external unless deterministic in-wallet finalization is fully tested.

---

## Sighash details

For segwit v0 P2WSH spends:

- use witness script as scriptCode in sighash computation,
- use prevout amount from witness_utxo/non_witness_utxo resolution,
- enforce `SIGHASH_ALL` only for this rollout unless explicit policy extension.

Reject any other ECDSA sighash type with `UnsafeSighash`.

---

## Signature self-check

After signing each ECDSA signature:

- verify against derived pubkey + computed message before insertion,
- reject input on verification failure (`InvalidSignature`).

This mirrors Taproot self-check philosophy.

---

## Partial sig mapping rules

For each signature:

- map by exact compressed pubkey used in script,
- append sighash type as required by PSBT format,
- do not overwrite existing valid identical signature unless replacement policy is explicit.

Conflict handling:

- if existing signature under same key differs, reject instead of replacing silently.

---

## Failure policy

Per input:

- owned + signable + policy satisfied => sign.
- owned + policy invalid/mismatch => hard error.
- not owned => skip.

Global:

- if no inputs signed and at least one candidate should have been owned, return error.
- if all candidate inputs are foreign, returning unchanged PSBT is acceptable (matches current behavior), but document and test.

---

## Tests

Add signing tests with deterministic fixtures:

1. `signs_keyc_branch_with_older_satisfied`
   - exact descriptor under test: `wsh(or_d(sortedmulti(2,A,B,C),and_v(v:pk(C),older(4320))))`
   - fixture should be constructed so keyC branch is the only satisfiable branch for this signer context
2. `rejects_keyc_branch_when_older_unsatisfied`
3. `rejects_on_script_hash_mismatch`
4. `rejects_on_wrong_origin_or_path`
5. `rejects_on_unsupported_sighash`
6. `partial_sigs_contains_expected_pubkey_signature`
7. `ecdsa_signature_self_check_passes`
8. `foreign_p2wsh_input_not_signed`

Consensus cross-check test:

- deserialize signed PSBT,
- reconstruct spending tx/witness with selected branch,
- verify script evaluation using rust-bitcoin/script utilities (or trusted test helper).

---

## Security notes

- Preserve existing digest recheck (`review.digest`) exactly.
- Never sign before policy/ownership/timelock checks pass.
- Never leak witness script or signatures in debug logs.

---

## Acceptance criteria

- Supported miniscript P2WSH inputs can be signed via partial signatures.
- Unsupported/unsafe conditions fail closed.
- Existing taproot/legacy signing tests remain green.
- New signing fixtures pass.
- `cargo fmt --all` and `cargo clippy` clean.
- `just size` run and delta documented (sighash + signing paths may touch heap).
- `just test` passes.
