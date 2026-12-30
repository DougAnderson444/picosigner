# 0040 — Miniscript satisfaction planner (deterministic branch selection)

## Objective

Given a verified P2WSH miniscript input and owned keys, compute exactly one acceptable satisfaction plan (or reject), including timelock requirements and witness skeleton.

This planner is the bridge between policy parsing (0020/0030) and actual ECDSA signing (0050).

---

## Why this milestone exists

PSBT alone is not enough to safely infer which miniscript branch should be satisfied.

The signer must compute satisfaction intent itself to prevent:

- ambiguous branch interpretation,
- malformed witness construction,
- signing for unexpected policy paths.

---

## New module

Create `wallet/src/miniscript_satisfy.rs`.

### Core API

```text
plan_satisfaction(
  policy: &PolicyModel,
  ownership: &InputOwnership,
  txin_sequence: Sequence,
) -> Result<SatisfactionPlan, WalletError>
```

`SatisfactionPlan` minimum fields:

- `selected_branch_id: u8`
- `required_keys: Vec<KeyRef>`
- `sighash_keys: Vec<KeyRef>` // keys we will actually sign with
- `required_sequence_min: Option<u32>`
- `sequence_satisfied: bool`
- `witness_template: Vec<WitnessItemTemplate>`

`WitnessItemTemplate` enum example:

- `Signature(KeyRef)`
- `PushTrue`
- `PushFalse`
- `Script`
- `Placeholder` (only if needed internally)

---

## Deterministic branch selection policy

Define strict selection precedence for v1:

1. Enumerate satisfiable branches from `PolicyModel`.
2. Filter branches where:
   - required keys are subset of owned keys,
   - `older(n)` requirement is met by sequence semantics.
3. If 0 branches -> `PolicyRejected`.
4. If 1 branch -> select it.
5. If >1 branches -> reject with `AmbiguousSatisfaction` (new error).
   - Do **not** pick “first” silently.

Future optimization can allow user branch choice, but v1 must be deterministic and fail-closed.

---

## Relative timelock enforcement (`older(n)`)

Implement BIP68-consistent checks for subset used:

- Ensure transaction version/sequence semantics are compatible.
- Reject if sequence disables relative locktime.
- Compare required `n` with input sequence units/flags as applicable.

For this milestone, support numeric `older(n)` as used in target descriptor.

Edge cases to handle explicitly:

- sequence final / disabled flag set,
- unit mismatch (time-based vs block-based flags),
- required value greater than sequence masked value.

---

## Witness shape generation

For each supported branch type produce witness skeleton ordering exactly as consensus expects.

For target example (`or_d(sortedmulti(2,A,B,C),and_v(v:pk(C),older(4320)))`):

- Sortedmulti branch skeleton: `sigX sigY <script>` (where `X,Y` are the selected 2-of-3 signer keys) plus required branch booleans as dictated by `or_d` form.
- `pk+older` branch skeleton: `sigC <branch discriminator(s)> <script>`.

Implementation strategy:

- Keep miniscript-driven transformation rules in one table/match.
- Add invariant tests for witness item ordering.

---

## Integration points

### `wallet/src/review.rs`

Expose planned branch metadata in review object:

- selected branch ID (if determinable pre-sign),
- required keys count/identifiers,
- timelock requirement and status.

If ambiguous or unsatisfied, add warning(s).

### `wallet/src/sign.rs`

Consume `SatisfactionPlan` to know:

- which key(s) to sign with,
- expected witness placement.

---

## Tests

Add planner tests:

1. `single_satisfiable_branch_selected`
2. `no_satisfiable_branch_rejected`
3. `multiple_satisfiable_branches_rejected_as_ambiguous`
4. `older_sequence_satisfied_accepts`
5. `older_sequence_mismatch_rejects`
6. `witness_template_for_target_sortedmulti_or_d_shape_is_stable`

Use small fixtures with hand-checkable expectations.

---

## Security notes

- Never infer branch from partial existing witness stack supplied by coordinator.
- Never silently choose between multiple valid branches.
- Never proceed if timelock constraints are not proven satisfied.

---

## Implementation checklist

### Module setup

- [ ] Create `wallet/src/miniscript_satisfy.rs`.
- [ ] Define `SatisfactionPlan`, `WitnessItemTemplate` types.
- [ ] Export `plan_satisfaction` via `wallet/src/lib.rs`.
- [ ] Add `WalletError::AmbiguousSatisfaction`.

### Branch selection

- [ ] Enumerate satisfiable branches from `PolicyModel`.
- [ ] Filter by: owned keys ⊇ required keys AND `older(n)` sequence satisfied.
- [ ] 0 satisfiable → `PolicyRejected`.
- [ ] 1 satisfiable → select.
- [ ] >1 satisfiable → `AmbiguousSatisfaction` (never silently pick first).

### Relative timelock enforcement

- [ ] Implement BIP68-consistent `older(n)` checks.
- [ ] Reject if sequence has disabled-relative-locktime flag set.
- [ ] Handle unit mismatch (time-based vs block-based flags).
- [ ] Reject if required `n` > sequence masked value.

### Witness shape generation

- [ ] Produce `Vec<WitnessItemTemplate>` in consensus-correct order per branch type.
- [ ] Cover sortedmulti branch skeleton: `sigX sigY <script>`.
- [ ] Cover `pk+older` branch skeleton: `sigC <discriminators> <script>`.
- [ ] Add invariant test for witness item ordering.

### Integration

- [ ] Expose `SatisfactionPlan` branch/timelock data in `wallet/src/review.rs` review object.
- [ ] Integrate `plan_satisfaction` call in `wallet/src/sign.rs` before key selection.

### Tests

- [ ] `single_satisfiable_branch_selected`
- [ ] `no_satisfiable_branch_rejected`
- [ ] `multiple_satisfiable_branches_rejected_as_ambiguous`
- [ ] `older_sequence_satisfied_accepts`
- [ ] `older_sequence_mismatch_rejects`
- [ ] `witness_template_for_target_sortedmulti_or_d_shape_is_stable`

---

## Acceptance criteria

- [ ] Planner emits deterministic single-branch plans or fail-closed errors.
- [ ] `older(n)` requirements are validated against sequence.
- [ ] Witness template generation exists for supported subset.
- [ ] Review/sign layers can consume planner output.
- [ ] `just test` passes.

---

## Agent execution rules

When executing this milestone, the agent **must**:

1. Tick every finished item in the "Implementation checklist" and "Acceptance criteria" sections above as work is committed.
2. Run `just size` and document delta if BSS changes materially.
3. Update `docs/plans/miniscript/0090-implementation-checklist.md` in the same commit that completes the relevant work — tick every item that is now done, including tests and exit criteria.
4. If implementation differs from this plan, add a `> Plan drift: <reason>` blockquote in the relevant section of **this file** in the same commit.
5. Never auto-resolve ambiguous branches; fail-closed is the only acceptable behaviour.
