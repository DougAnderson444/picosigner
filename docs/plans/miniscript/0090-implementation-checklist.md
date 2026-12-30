# 0090 — Miniscript implementation execution checklist

This is the single execution tracker for the miniscript/P2WSH support program.

**If you were told to "execute the next step of the roadmap", start here:**

1. Find the first phase below that has at least one `- [ ]` item (ignoring size-gate lines, which require a human to run `just size`).
2. Open the linked microplan for that phase.
3. Follow the algorithm in `0000-roadmap.md` § "How to find and execute the next step".

---

---

## How to use this checklist

- Execute in order.
- Keep PRs small and milestone-scoped.
- Do not merge a phase unless its acceptance checks pass.
- If implementation differs from plan, update the relevant plan file with a brief “plan drift” note in the same PR.

---

## Global non-negotiables (every PR)

- [ ] No logging/transmission of entropy, mnemonics, seeds, xprvs, full PSBTs, or signatures.
- [ ] Preserve review→sign digest binding behavior.
- [ ] Keep Bitcoin logic in `wallet/`; UI logic in `picosigner/`.
- [ ] Keep geometry in `layout.rs` and read it from both draw + touch paths.
- [ ] All `wallet/*` and `ui/*` code compiles `no_std`; verify with `just check-embedded`.
- [ ] `cargo fmt --all` clean before every PR (not only before final merge).
- [ ] `cargo clippy` clean before every PR.
- [ ] Run targeted tests for touched area.
- [ ] Before final merge, `just test` passes.

---

## Phase 0 — Repo prep and baseline snapshot (no behavior change)

### Tasks

- [ ] Create/confirm branch for miniscript program.
- [ ] Record baseline:
  - [ ] `just test`
  - [ ] `just size`
- [ ] Add a short engineering note in PR description listing:
  - [ ] current supported signing types
  - [ ] explicit miniscript gap statement

### Suggested PR split

- **PR-0 (optional):** baseline capture + zero-code docs note.

### Exit criteria

- [ ] Baseline test/size results captured.

---

## Phase 1 — Descriptor wallet model foundation → [`0010-descriptor-wallet-model.md`](0010-descriptor-wallet-model.md)

### Core code tasks

- [x] Add policy model types in `wallet/src/lib.rs`:
  - [x] `WalletPolicyKind` (legacy/custom)
  - [x] `CustomDescriptorPolicy`
- [x] Add new explicit error variants for unsupported/canonicalization cases.
- [x] Add custom descriptor constructor path to `WalletSession`.
- [x] Extend descriptor cache restore flow to support custom descriptors.
- [x] Ensure `export()` works for custom policy.
- [x] Ensure legacy constructor/restore behavior remains unchanged.
- [x] Ensure app can load persisted custom descriptor wallet state without panic.

### Size gate

- [ ] Run `just size` and record BSS delta introduced by new types.

### Tests

- [x] Custom descriptor cache roundtrip test.
- [x] Wrong passphrase cache rejection test.
- [x] Mutated descriptor cache rejection test.
- [x] Legacy cache regression test.
- [x] Checksum-missing rejection test.
- [x] Non-canonical descriptor rejection test.
- [x] App integration test: load custom descriptor cache → `Screen::Home`.

### Suggested PR split

- **PR-1A:** types + constructor scaffolding + compile green.
- **PR-1B:** parser/cache integration + tests.

### Risk level

- **Medium** (state model changes touch broad code paths).

### Exit criteria

- [x] All new tests green.
- [x] Legacy behavior unchanged.
- [ ] `just size` run and BSS delta recorded (size gate above).

---

## Phase 2 — Descriptor subset + policy parser → [`0020-descriptor-subset-and-policy-parser.md`](0020-descriptor-subset-and-policy-parser.md)

### Core code tasks (Phase 2)

- [ ] Create `wallet/src/miniscript_policy.rs`.
- [ ] Implement descriptor parse + canonical reserialize checks.
- [ ] Enforce v1 subset allowlist (`wsh` + supported nodes only).
- [ ] Build normalized policy tree representation.
- [ ] Extract deterministic key metadata.
- [ ] Build deterministic branch descriptors for supported `or_d` structures.
- [ ] Add policy summary formatter helper for review rendering.

### Size gate (Phase 2)

- [ ] Run `just size`; miniscript parser + policy tree may increase heap working set. Document the delta.

### Tests

- [ ] Supported descriptor parses successfully.
- [ ] Unsupported node types reject.
- [ ] Non-`wsh` wrappers reject.
- [ ] Branch extraction stable/deterministic.
- [ ] Policy summary deterministic test.

### Suggested PR split

- **PR-2A:** parser + canonicalization + subset checks.
- **PR-2B:** branch extraction + summary helper + tests.

### Risk level

- **Medium** (new semantics layer; mostly isolated).

### Exit criteria

- [ ] Strict subset enforcement in place.
- [ ] Deterministic policy model available.

---

## Phase 3 — P2WSH ownership verification → [`0030-p2wsh-ownership-verification.md`](0030-p2wsh-ownership-verification.md)

### Core code tasks

- [ ] Create `wallet/src/miniscript_ownership.rs`.
- [ ] Verify `witness_script` presence for P2WSH candidates.
- [ ] Verify `SHA256(witness_script)` equals prevout script commitment.
- [ ] Re-derive keys from origin/path and compare exact pubkeys in script.
- [ ] Produce structured ownership result object.
- [ ] Add miniscript-specific review warnings/errors.
- [ ] Integrate ownership checks into review/sign preconditions.

### Tests

- [ ] Hash commitment success case.
- [ ] Script hash mismatch rejection.
- [ ] Wrong fingerprint rejection.
- [ ] Wrong path rejection.
- [ ] Pubkey mismatch rejection.
- [ ] Foreign input skip behavior test.

### Suggested PR split

- **PR-3A:** ownership module + hash checks.
- **PR-3B:** key origin/path matching + warning plumbing.

### Risk level

- **High** (security-critical ownership gating).

### Exit criteria

- [ ] Input ownership proof is seed/path/key exact.
- [ ] Script-hash mismatch can never be signed.

---

## Phase 4 — Satisfaction planner → [`0040-miniscript-satisfaction-planner.md`](0040-miniscript-satisfaction-planner.md)

### Core code tasks

- [ ] Create `wallet/src/miniscript_satisfy.rs`.
- [ ] Enumerate satisfiable branches from policy + owned keys.
- [ ] Implement deterministic single-branch selection rules.
- [ ] Reject ambiguity with explicit error.
- [ ] Enforce `older(n)` sequence semantics.
- [ ] Generate witness template/skeleton for supported forms.
- [ ] Expose branch/timelock details for review model.

### Tests

- [ ] Single-branch selected case.
- [ ] No satisfiable branch rejection case.
- [ ] Ambiguous-branch rejection case.
- [ ] `older` satisfied/unsatisfied tests.
- [ ] Witness template shape stability test.

### Suggested PR split

- **PR-4A:** branch selection + ambiguity rules.
- **PR-4B:** timelock + witness template details.

### Risk level

- **High** (consensus/witness semantics).

### Exit criteria

- [ ] Planner output deterministic and fail-closed.

---

## Phase 5 — P2WSH signing integration → [`0050-p2wsh-signing-integration.md`](0050-p2wsh-signing-integration.md)

### Core code tasks

- [ ] Integrate ownership + planner into `wallet/src/sign.rs` loop.
- [ ] Add P2WSH ECDSA sighash path.
- [ ] Enforce `SIGHASH_ALL` for rollout scope.
- [ ] Insert signatures into `partial_sigs` deterministically.
- [ ] Verify each signature before export.
- [ ] Keep existing P2WPKH/Taproot behavior intact.

### Tests

- [ ] KeyC happy-path signing fixture test.
- [ ] `older` mismatch reject test.
- [ ] Wrong origin/path/script-hash reject tests.
- [ ] Unsafe sighash reject test.
- [ ] Partial sig mapping correctness test.
- [ ] Regression tests for existing signing modes.

### Suggested PR split (Phase 5)

- **PR-5A:** integration plumbing + basic sign success.
- **PR-5B:** negative matrix + self-check behavior.

### Size gate (Phase 5)

- [ ] Run `just size` after signing integration; sighash + signing paths touch heap. Document delta.

### Risk level

- **Very High** (signature production path).

### Exit criteria

- [ ] Supported miniscript P2WSH inputs are signable.
- [ ] Unsupported/unsafe cases fail closed.

---

## Phase 6 — Review UX + P2WSH change detection → [`0060-review-ui-and-change-detection.md`](0060-review-ui-and-change-detection.md)

### Core code tasks (Phase 6)

- [ ] Add new `Screen` variant(s) to `ui/src/lib.rs` **first** (step 1 of architecture.md "Adding a screen").
- [ ] Extend `PsbtReview` with per-input policy review data.
- [ ] Extend wallet review pipeline to populate policy/branch/timelock details.
- [ ] Add review pagination state in `AppState`.
- [ ] Add new layout geometry in `picosigner/src/layout.rs`.
- [ ] Add new review rendering in `screens.rs` using `draw_footer_action` for all new footers.
- [ ] Add touch actions in `touch.rs` for review paging, reading geometry from `layout.rs` (no duplicate rect literals).
- [ ] Add dispatch transitions in `dispatch.rs`.
- [ ] Require review-page completion before sign action.
- [ ] Extend change detection to include descriptor P2WSH outputs.
- [ ] **Activate `ReviewWarning` rendering**: wire `review.warnings` to a visible UI path; confirm no defined variant is silently discarded.

### Krux-derived sequence checks (explicit; from `0060`)

- [ ] Implement signing-review sequence exactly as documented in `0060` section “A) Signing review flow sequence”:
  - [ ] pre-load descriptor warning gate,
  - [ ] post-load warnings in required order,
  - [ ] processing warnings in required order,
  - [ ] summary-first then detailed review pages,
  - [ ] touch equivalent for review-again / sign / back.
- [ ] Implement descriptor-load/review sequence from `0060` section “B) Descriptor load/review flow sequence”:
  - [ ] mismatch delta presentation,
  - [ ] wallet context switch confirmation,
  - [ ] change-address-undetermined warning gate,
  - [ ] descriptor attribute review (keys, fingerprints, origins, xpub, local-key highlighting).
- [ ] Implement deterministic miniscript formatting requirements from `0060` section “C) Miniscript policy text rendering behavior”.
- [ ] Keep PicoSigner footer/touch conventions (no button-page cloning).

### Emulator/goldens (Phase 6)

- [ ] Add deterministic scenes in `emulator/src/scenes.rs`; scenes must load fixtures from `emulator/fixtures/` only — never from the gitignored `emulator/input.psbt`.
- [ ] Add fixture inputs in `emulator/fixtures/`.
- [ ] Confirm two-render determinism passes (`just test` runs every scene twice).
- [ ] Run `just bless` only for intentional visual changes.
- [ ] Review golden diffs manually.

### Tests

- [ ] App review gating tests.
- [ ] Touch navigation tests.
- [ ] Review model warning tests.
- [ ] Golden tests updated and green.

### Suggested PR split

- **PR-6A:** wallet review model + app state paging.
- **PR-6B:** UI draw/touch/dispatch + scenes/goldens.
- **PR-6C:** P2WSH change verification logic + tests.

### Risk level

- **High** (security UX correctness + broad UI touches).

### Exit criteria

- [ ] User can review miniscript policy context before signing.
- [ ] P2WSH change verification behaves safely.

---

## Phase 6.5 — Emulator-first validation gate → [`0080-emulator-first-validation.md`](0080-emulator-first-validation.md)

### Core code/tasks

- [ ] Prepare deterministic emulator fixtures for miniscript happy + negative cases.
- [ ] Verify manual emulator review/sign flow using `0080` sequence.
- [ ] Confirm signed output file contains expected miniscript partial signatures.
- [ ] Confirm negative fixtures are rejected and remain unsigned.
- [ ] Add/verify emulator scenes for miniscript review + warning pages.

### Validation commands

- [ ] `just emulate` (interactive manual flow)
- [ ] `just test` (scene/golden integration checks)

### Exit criteria

- [ ] Emulator can exercise full miniscript review/sign happy path.
- [ ] Emulator rejects timelock/hash mismatch negatives as expected.
- [ ] Scene coverage exists for new review/warning screens.

---

## Phase 7 — Fixture matrix + final hardening → [`0070-test-fixtures-and-rollout.md`](0070-test-fixtures-and-rollout.md)

### Fixture-spec anchor (`0071`)

- [ ] Create/use fixture generator and manifest that satisfies `0071-fixture-spec-keyc.md`.
- [ ] Confirm primary fixture descriptor exactly matches:
  - `wsh(or_d(sortedmulti(2, xpubA, xpubB, xpubC), and_v(v:pk(xpubC), older(4320))))`

### Core code/tasks

- [ ] Add full fixture matrix files (happy + negative + ambiguous + unsupported).
- [ ] Add/complete end-to-end consensus validation tests.
- [ ] Confirm memory/resource envelope remains acceptable.
- [ ] Re-run full suite and size checks.

### Final validation commands

- [ ] `just test`
- [ ] `just size`
- [ ] (if visuals changed) `just bless` + reviewed diff

### Security sign-off checklist

- [ ] No secret-bearing logs introduced.
- [ ] Digest binding preserved.
- [ ] Unsupported policy cannot reach successful sign.
- [ ] Ambiguous branch cannot reach successful sign.
- [ ] Wrong script hash/origin/path/key cannot be signed.
- [ ] Unverified change not marked as verified.
- [ ] `ReviewWarning` rendering confirmed live: all variants defined in this program produce visible UI output (security.md finding #3).
- [ ] Scan-enter heap invariant confirmed: `PolicyModel` and miniscript allocations do not persist into the scan transition.

### Suggested PR split

- **PR-7A:** fixtures + parser/ownership/planner matrix tests.
- **PR-7B:** end-to-end consensus tests + final docs wording.

### Risk level

- **Medium** (mostly validation, less architecture churn).

### Exit criteria

- [ ] Full matrix green.
- [ ] Security checklist complete.
- [ ] Docs accurately describe supported subset only.

---

## Cross-phase “stop the line” conditions

If any are true, pause and fix before continuing:

- [ ] A warning path allows signing anyway under strict policy.
- [ ] A branch-selection ambiguity is auto-resolved silently.
- [ ] Script-hash commitment is bypassable.
- [ ] Existing Taproot/P2WPKH tests regress.
- [ ] BSS growth indicates risky memory regression.

---

## Deliverables summary

By end of program, these must exist:

- [ ] New wallet miniscript modules and tests.
- [ ] Updated review/sign pipelines with deterministic miniscript behavior.
- [ ] Updated touch review UX and goldens.
- [ ] Fixture matrix for positive/negative scenarios.
- [ ] Final docs and acceptance evidence (`just test`, `just size`).

---

## Suggested milestone-to-PR map (quick reference)

- PR-1A/1B: `0010`
- PR-2A/2B: `0020`
- PR-3A/3B: `0030`
- PR-4A/4B: `0040`
- PR-5A/5B: `0050`
- PR-6A/6B/6C: `0060`
- PR-7A/7B: `0070`

This map is intentionally conservative; combine only if review complexity stays low and security review remains clear.
