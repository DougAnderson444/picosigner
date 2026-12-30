# 0070 — Fixture matrix, validation strategy, and rollout gates

## Objective

Define exhaustive fixtures/tests and final rollout gates for miniscript support.

This milestone ensures the prior implementation milestones are provably correct and resilient.

---

## Fixture inventory

Canonical fixture details (descriptor/origin/path/sequence/expected outcomes) are specified in:

- `0071-fixture-spec-keyc.md`

Create deterministic fixture set (prefer host-side generation scripts committed alongside static fixtures):

1. `miniscript_keyc_happy.psbt`
   - descriptor: `wsh(or_d(sortedmulti(2,A,B,C),and_v(v:pk(C),older(4320))))`
   - satisfiable keyC branch, sequence meets requirement.
   - primary feature acceptance fixture for this project milestone.
2. `miniscript_wrong_script_hash.psbt`
3. `miniscript_wrong_origin.psbt`
4. `miniscript_wrong_derivation.psbt`
5. `miniscript_older_mismatch.psbt`
6. `miniscript_sortedmulti_branch_selected.psbt`
   - same descriptor, but fixture conditions make sortedmulti branch satisfiable/selected.
7. `miniscript_ambiguous_branch.psbt`
   - same descriptor, fixture conditions make both branches satisfiable to verify ambiguity rejection policy.
8. `miniscript_unsupported_feature.psbt`

Place runtime review fixture(s) under:

- `emulator/fixtures/` for deterministic UI scenes.

Keep private keys used for test fixture generation synthetic and dedicated to tests.

---

## Test layers

## Layer A — parser/policy unit tests

Covers:

- subset acceptance/rejection,
- canonicalization,
- branch extraction,
- summary determinism.

## Layer B — ownership verification tests

Covers:

- script hash commitment,
- fingerprint/path/key mismatch handling,
- foreign input behavior.

## Layer C — satisfaction planner tests

Covers:

- branch determinism,
- ambiguity rejection,
- `older(n)` sequence semantics.

## Layer D — signing tests

Covers:

- partial sig insertion correctness,
- unsafe sighash rejection,
- self-verification behavior,
- unchanged behavior for legacy/taproot paths.

## Layer E — review/UI tests

Covers:

- warnings propagation,
- review gating logic,
- touch/dispatch correctness,
- golden images for policy pages.

## Layer F — end-to-end consensus checks

For signed fixtures:

- construct final witness (if not finalized by signer, finalize in test harness),
- verify script consensus success with reference evaluator,
- assert failure for intentionally invalid fixtures.

---

## Performance/memory gates

Run and record:

- `just size` before/after miniscript changes.
- targeted heap-sensitive scan/sign tests (ensure no long-lived allocations leak into scan path).

Define explicit guardrail:

- if BSS grows unexpectedly, stop and investigate.
- if heap pressure regresses review/signing stability, optimize parser/planner allocations.

---

## Security regression checklist

Before merge:

- [ ] No secret-bearing logs added.
- [ ] Digest recheck before sign remains intact.
- [ ] Unsupported policy cannot reach successful sign path.
- [ ] Ambiguous branch cannot reach successful sign path.
- [ ] Wrong script hash/origin/path/key cannot be signed.
- [ ] Unverified change is not silently marked verified.

---

## Rollout strategy

1. Land wallet-core support + tests first.
2. Land UI/review changes + scenes/goldens.
3. Run full `just test`.
4. Run hardware sanity pass for review UX readability and touch flow.
5. Only then enable/advertise miniscript support in user-facing docs.

Do not claim support for unsupported miniscript fragments; document exact subset.

---

## Final acceptance criteria

- Full fixture matrix passes.
- Golden updates reviewed and intentional.
- Legacy signing behavior unchanged.
- Memory/security gates pass.
- `just test` passes cleanly.
