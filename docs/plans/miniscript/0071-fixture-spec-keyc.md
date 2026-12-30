# 0071 — Fixture spec: keyC miniscript descriptor (primary use case)

## Objective

Define reproducible fixture specs for the primary miniscript signing scenario:

`wsh(or_d(sortedmulti(2, xpubA, xpubB, xpubC), and_v(v:pk(xpubC), older(4320))))`

This file is the canonical source for generating PSBT fixtures referenced by `0070` and emulator validation in `0080`.

---

## Scope

- Deterministic fixture generation inputs.
- Required PSBT fields per fixture.
- Expected review/sign outcomes.
- Assertions for host tests and emulator manual checks.

Not in scope:

- Production key material.
- Fuzz/property generation (that can be added later).

---

## Deterministic fixture seed model (test-only)

Use synthetic test seeds only.

Recommended deterministic setup:

- Network: `Signet` (or `Testnet4`; pick one and keep it consistent across all fixtures)
- `seedA`, `seedB`, `seedC`: fixed 32-byte arrays in generator source.
- BIP32 account paths (example):
  - `xpubA`: `m/48'/1'/0'/2'` (test multisig-style account)
  - `xpubB`: `m/48'/1'/0'/2'`
  - `xpubC`: `m/48'/1'/0'/2'`
- Child path used in fixture input key(s):
  - `/<branch>/<index>` with deterministic values per case.

Important:

- Keep descriptor origin/path metadata aligned to actual derived keys.
- Do not use any existing real wallet material.

---

## Descriptor canonical target

Primary descriptor under test:

`wsh(or_d(sortedmulti(2,[fpA/pathA]xpubA/<0;1>/*,[fpB/pathB]xpubB/<0;1>/*,[fpC/pathC]xpubC/<0;1>/*),and_v(v:pk([fpC/pathC]xpubC/<0;1>/*),older(4320))))#<checksum>`

Notes:

- Use actual computed fingerprints/checksum in fixtures.
- Keep one canonical serialization string in generator output; tests should compare against this exact canonical form.

---

## Common PSBT template requirements (all fixtures)

For each candidate miniscript input:

- `witness_utxo` present with value and P2WSH `script_pubkey`.
- `witness_script` present and matches descriptor leaf script.
- `bip32_derivation` entries present for relevant script keys.
- Input sequence explicitly set (never default implicit) so `older(4320)` behavior is deterministic.
- Sighash type set to `SIGHASH_ALL` (or unset if code defaults to ALL and this behavior is under test).

Transaction-level defaults:

- Version: set deterministically (e.g., 2).
- Single input/single output for minimal fixtures unless a test requires more.
- Output script/value deterministic.

---

## Fixture definitions

## 1) `miniscript_keyc_happy.psbt` (primary acceptance)

Intent:

- Sign as keyC using `and_v(v:pk(xpubC),older(4320))` branch.

Required construction:

- Input script matches primary descriptor.
- keyC derivation metadata valid and matches wallet session seed.
- `sequence` satisfies `older(4320)`.
- Fixture conditions make keyC branch the only satisfiable branch for this signer context.
  - Example: only keyC is owned by current wallet session; no A/B ownership.

Expected result:

- Review succeeds with no blocking warning.
- Planner selects keyC+older branch.
- Signing adds exactly one partial signature for keyC pubkey.
- Output PSBT digest matches reviewed digest guard flow.

Assertions:

- `partial_sigs.len()` increment = 1 for target input.
- Signature key equals derived script pubkey for keyC.
- Signature verifies against computed P2WSH sighash.

---

## 2) `miniscript_older_mismatch.psbt`

Intent:

- Same descriptor/key ownership, but timelock requirement unsatisfied.

Required construction:

- Everything identical to happy fixture except input `sequence` fails `older(4320)` checks.

Expected result:

- Review warns or indicates timelock unmet.
- Signing must fail/skip (per strict policy path, fail-closed for owned candidate input).
- No new partial signature for keyC.

Assertions:

- planner returns unsatisfied or policy rejection.
- `partial_sigs` unchanged.

---

## 3) `miniscript_wrong_script_hash.psbt`

Intent:

- Detect script commitment mismatch.

Required construction:

- Provide `witness_script`, but set prevout `script_pubkey` to a different P2WSH hash.

Expected result:

- Ownership verification fails (`ScriptHashMismatch` class).
- Signing rejected.

Assertions:

- no signature inserted.
- warning/error path deterministic.

---

## 4) `miniscript_wrong_origin.psbt`

Intent:

- Reject incorrect fingerprint metadata.

Required construction:

- Keep key bytes/script otherwise correct.
- Set keyC origin fingerprint to wrong value.

Expected result:

- Ownership check fails.
- No signature added.

---

## 5) `miniscript_wrong_derivation.psbt`

Intent:

- Reject sibling/wrong derivation path.

Required construction:

- Fingerprint may match, but path points to non-matching child.

Expected result:

- Derived pubkey mismatch; signing rejected.
- No signature added.

---

## 6) `miniscript_sortedmulti_branch_selected.psbt`

Intent:

- Exercise alternative branch selection (`sortedmulti(2,...)`).

Required construction:

- Sequence may satisfy older, but signer context/metadata should make sortedmulti branch the selected satisfiable branch for this test.
- If signer controls enough keys for 2-of-3, ensure planner chooses according to deterministic rules.

Expected result:

- Branch selected = sortedmulti branch.
- Required number of signatures inserted for owned keys (depending on signer ownership model in test).

---

## 7) `miniscript_ambiguous_branch.psbt`

Intent:

- Verify ambiguity rejection policy.

Required construction:

- Make both branches satisfiable under planner criteria.

Expected result:

- Planner returns `AmbiguousSatisfaction` (or equivalent).
- No signing performed for that input.

---

## 8) `miniscript_unsupported_feature.psbt`

Intent:

- Ensure unsupported miniscript nodes are fail-closed.

Required construction:

- Use descriptor/script outside allowed subset (e.g., `after`, `thresh`, etc. as defined by `0020` restrictions).

Expected result:

- parse/policy analysis rejects with `UnsupportedDescriptorFeature`.
- No signing path reached.

---

## Generator implementation guidance

Recommended location:

- `wallet/tests/fixtures/` or `wallet/src/test_support/` (choose one and keep consistent)
- commit generated `.psbt` binaries in `emulator/fixtures/` for deterministic UI tests

Generator responsibilities:

1. Derive test xpubs/children from fixed seeds.
2. Build canonical descriptor string and checksum.
3. Build unsigned tx + prevouts deterministically.
4. Populate PSBT maps (`witness_utxo`, `witness_script`, derivations, sighash where needed).
5. Emit fixture files with stable names.
6. Emit human-readable manifest (`.json` or `.md`) with:
   - descriptor string,
   - key fingerprints,
   - paths,
   - expected branch,
   - expected pass/fail.

---

## Manifest schema (recommended)

Per fixture include:

- `name`
- `network`
- `descriptor`
- `input_index`
- `expected_outcome` (`signs` | `rejects`)
- `expected_branch` (`keyc_older` | `sortedmulti` | `none`)
- `expected_warning_or_error`
- `expected_partial_sig_pubkeys` (hex list)

This makes emulator and unit/integration checks share the same oracle.

---

## Emulator-specific mapping

For `0080` manual flow:

- Copy fixture under test to emulator input path.
- Use same wallet seed/passphrase/network as manifest entry.
- Validate on-screen branch/timelock text equals manifest expectation.
- Validate signed output partial sig pubkeys equals manifest expectation.

---

## Acceptance criteria

- [ ] All fixture files are reproducible from deterministic generator inputs.
- [ ] Primary fixture exactly matches the keyC descriptor use case.
- [ ] Each fixture has explicit expected branch/outcome metadata.
- [ ] Fixtures are usable by both host tests and emulator workflow.

---

## Implementation checklist

### Generator

- [ ] Derive test xpubs/children from fixed seeds (committed in generator source).
- [ ] Build canonical descriptor string with correct checksum.
- [ ] Build unsigned tx + prevouts deterministically.
- [ ] Populate PSBT maps: `witness_utxo`, `witness_script`, `bip32_derivation`, sighash where needed.
- [ ] Input sequence set explicitly for all fixtures (never implicit default).
- [ ] Emit all 8 fixture `.psbt` files with stable names.
- [ ] Emit manifest (`.json` or `.md`) with per-fixture: name, network, descriptor, input_index, expected_outcome, expected_branch, expected_warning_or_error, expected_partial_sig_pubkeys.

### Fixture files

- [ ] `miniscript_keyc_happy.psbt` — keyC+older branch, sequence satisfies `older(4320)`.
- [ ] `miniscript_older_mismatch.psbt`
- [ ] `miniscript_wrong_script_hash.psbt`
- [ ] `miniscript_wrong_origin.psbt`
- [ ] `miniscript_wrong_derivation.psbt`
- [ ] `miniscript_sortedmulti_branch_selected.psbt`
- [ ] `miniscript_ambiguous_branch.psbt`
- [ ] `miniscript_unsupported_feature.psbt`

### Emulator copies

- [ ] All relevant fixtures copied to `emulator/fixtures/` with stable names.
- [ ] Manifest entries include emulator-specific mapping (seed/passphrase/network for manual flow).

---

## Agent execution rules

When executing this milestone, the agent **must**:

1. Tick every finished item in the "Implementation checklist" and "Acceptance criteria" sections above as work is committed.
2. Update `docs/plans/miniscript/0090-implementation-checklist.md` when the fixture matrix is complete.
3. If generated fixture values differ from this spec (e.g., descriptor canonical form changes), add a `> Plan drift: <reason>` blockquote in the relevant section of **this file** in the same commit.
4. Never use real key material in fixtures; all seeds must be synthetic constants committed in the generator source.
5. Generated `.psbt` binaries in `emulator/fixtures/` must be byte-for-byte reproducible from the committed generator.
