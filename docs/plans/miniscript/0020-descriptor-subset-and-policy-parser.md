# 0020 — Descriptor subset definition + miniscript policy parser

## Objective

Define and enforce the **supported miniscript descriptor subset** for initial rollout, then implement a parser/analyzer that converts descriptor + witness script into deterministic policy metadata used by review and signing.

This milestone still does not sign. It creates the “truth model” consumed by ownership checks and the signer.

---

## Why this milestone exists

“Support miniscript” is too broad. We need a strict allowlist so the device can:

- reason about safety,
- explain policy to the user,
- reject unsupported/ambiguous scripts predictably.

Without a formal subset, UX and signing can drift and produce unsafe assumptions.

---

## Supported subset (v1)

Initial allowlist (chosen to close the exact gap in `docs/plans/miniscript.md`):

- Top-level descriptor wrapper: `wsh(...)` only.
- Node patterns:
  - `pk(key)`
  - `multi(k, keys...)`
  - `sortedmulti(k, keys...)`
  - `older(n)`
  - wrappers needed for canonical form:
    - `v:pk(...)`
    - `and_v(a,b)`
    - `or_d(a,b)`
- No hashlocks, no `after(...)`, no `thresh(...)` (unless implemented fully), no `andor`, no `or_i` in v1.
- No fragments requiring unavailable witness elements from external state.

Conservative rule:

- If any node not explicitly supported appears, reject with `WalletError::UnsupportedDescriptorFeature`.

---

## New module and types

Create `wallet/src/miniscript_policy.rs`.

## Core public API

```text
analyze_descriptor(descriptor: &str, network: Network) -> Result<PolicyModel, WalletError>
analyze_witness_script(script: &ScriptBuf) -> Result<PolicyModel, WalletError>
```

`PolicyModel` should include (minimum):

- `descriptor_raw_canonical: String`
- `script_pubkey_type: enum { P2WSH }`
- `policy_tree: PolicyNode` (device-internal normalized tree)
- `keys: Vec<PolicyKey>` with stable identifiers
- `timelocks: Vec<RelativeLock>`
- `branches: Vec<BranchDescriptor>` (flattened selectable satisfaction branches)
- `security_flags: Vec<PolicyFlag>` (e.g., unsupported, ambiguous)

`PolicyKey` includes:

- logical key label/index (`A`,`B`,`C` style index assignment),
- origin fingerprint/path if provided,
- full key material needed to later derive and compare.

---

## Canonical branch representation

For review UX and deterministic signing, create branch records:

- `branch_id: u8`
- `description: String` (machine-generated, concise)
- `required_keys: Vec<KeyRef>`
- `required_older: Option<u32>`
- `witness_shape: WitnessShapeTemplate`

For descriptor (primary target use case):

- `wsh(or_d(sortedmulti(2,A,B,C),and_v(v:pk(C),older(4320))))`

minimum branch output should include two branches:

1. `sortedmulti(2,A,B,C)` (2 sigs from the sorted keyset, no relative timelock)
2. `pk(C)+older(4320)` (1 sig C + relative timelock)

---

## Implementation steps

## Step 1 — parse + canonical reserialize

- Use miniscript parser with `no_std` path compatible with wallet crate.
- Parse descriptor and ensure canonical text roundtrip.
- Ensure wrapper is `wsh`.

## Step 2 — build normalized internal tree

- Convert miniscript AST into a compact internal enum:
  - `Node::Pk`, `Node::Multi`, `Node::Older`, `Node::AndV`, `Node::OrD`, wrappers.
- Drop syntactic sugar while preserving semantics.

## Step 3 — validate supported node set

- Walk tree recursively.
- Reject first unsupported node with deterministic error.
- Add unit tests for each unsupported construct.

## Step 4 — extract keys and key origins

- Walk descriptor keys.
- Assign deterministic labels by first-seen preorder (A,B,C...).
- Preserve origin metadata for ownership checks in 0030.

## Step 5 — compute branch descriptors

- Traverse `or_d` structures.
- For each satisfiable branch in subset, compute:
  - required signature count,
  - required key set,
  - required `older` value if present,
  - witness template placeholder ordering.

Reject if:

- two branches collapse to indistinguishable witness requirements under our limited model,
- a branch requires mixed semantics not modeled.

## Step 6 — policy summary helper for UI

Add helper:

- `policy_summary(policy: &PolicyModel, max_lines: usize, max_cols: usize) -> heapless/Vec<String>`

Goal: produce deterministic, compact lines suitable for tiny-screen and larger touch-screen views.

Use Krux as content inspiration (show key mapping + policy tree), but keep formatting native to PicoSigner.

---

## Implementation checklist

### Module setup

- [ ] Create `wallet/src/miniscript_policy.rs`.
- [ ] Define `PolicyModel`, `PolicyKey`, `PolicyNode`, `BranchDescriptor`, `PolicyFlag`, `RelativeLock` types.
- [ ] Export `analyze_descriptor` and `analyze_witness_script` from `wallet/src/lib.rs`.

### Step 1 — parse + canonical reserialize

- [ ] Parse descriptor string using miniscript crate.
- [ ] Re-serialize and require exact string equality with input (canonicalization check).
- [ ] Reject if top-level wrapper is not `wsh`.

### Step 2 — normalized internal tree

- [ ] Convert miniscript AST to internal `PolicyNode` enum.
- [ ] Cover all subset-allowed node types: `Pk`, `Multi`, `SortedMulti`, `Older`, `AndV`, `OrD`, `VPk`.

### Step 3 — node allowlist enforcement

- [ ] Recursive tree walk; reject on first unsupported node with `UnsupportedDescriptorFeature`.
- [ ] Unit tests for each unsupported construct type.

### Step 4 — key extraction

- [ ] Assign deterministic A/B/C labels (preorder first-seen).
- [ ] Preserve origin fingerprint/path per key.
- [ ] Populate `PolicyKey` vec in `PolicyModel`.

### Step 5 — branch descriptors

- [ ] Traverse `or_d` structures to enumerate satisfiable branches.
- [ ] For each branch: compute required keys, required `older` value, witness template shape.
- [ ] Reject indistinguishable branches.
- [ ] Populate `BranchDescriptor` vec in `PolicyModel`.

### Step 6 — policy summary helper

- [ ] Implement `policy_summary(policy, max_lines, max_cols)`.
- [ ] Output is deterministic (same input → same lines).
- [ ] No lines consisting solely of closing parentheses.

### Tests

- [ ] `parse_supported_or_d_policy_ok`
- [ ] `parse_rejects_non_wsh_wrapper`
- [ ] `parse_rejects_unsupported_node_types`
- [ ] `branch_extraction_for_or_d_multi_and_older`
- [ ] `policy_summary_is_deterministic`
- [ ] `parse_sortedmulti_or_d_policy_ok`
- [ ] `noncanonical_descriptor_rejected`
- [ ] Host-only: long descriptor line-wrap behavior test.

---

## Tests

Add tests in `wallet/src/miniscript_policy.rs` (or `lib.rs` test module):

1. `parse_supported_or_d_policy_ok`
2. `parse_rejects_non_wsh_wrapper`
3. `parse_rejects_unsupported_node_types`
4. `branch_extraction_for_or_d_multi_and_older`
5. `policy_summary_is_deterministic`
6. `parse_sortedmulti_or_d_policy_ok`
7. `noncanonical_descriptor_rejected`

Include host-only tests for long descriptors to measure output line wrapping behavior.

---

## Security rules

- Parser errors must not include full descriptor if it may carry sensitive metadata comments (still public, but keep logs tight).
- No panics on malformed miniscript; all errors mapped.
- Reject unknown features rather than warning-only.

---

## Acceptance criteria

- [ ] A strict descriptor subset is codified and tested.
- [ ] Descriptor and witness script can be analyzed into one normalized `PolicyModel`.
- [ ] Branch/key/timelock metadata is available for next milestones.
- [ ] Unsupported descriptors fail closed with precise errors.
- [ ] All new modules compile `no_std` (verify with `just check-embedded`).
- [ ] `cargo fmt --all` and `cargo clippy` clean.
- [ ] `just size` run; BSS or heap growth documented here: <!-- delta: -->
- [ ] `just test` passes.

---

## Agent execution rules

When executing this milestone, the agent **must**:

1. Tick every finished item in the "Implementation checklist" and "Acceptance criteria" sections above as work is committed.
2. Run `just size` and fill in the delta in the acceptance criteria line before marking that item done.
3. Update `docs/plans/miniscript/0090-implementation-checklist.md` in the same commit that completes the relevant work — tick every item that is now done, including tests and exit criteria.
4. If implementation differs from this plan, add a `> Plan drift: <reason>` blockquote in the relevant section of **this file** in the same commit.
5. Do not widen the `pub` surface of internal helpers unless this plan explicitly requires it.
6. All new code in `wallet/` and `ui/` must compile `no_std`; verify with `just check-embedded` before marking complete.
