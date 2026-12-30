# Miniscript support microplans: master roadmap

This folder decomposes `docs/plans/miniscript.md` into small, ordered implementation plans.

Read and execute in order. Each file has precise scope, architecture targets, test matrix, and acceptance criteria.

---

## External workflow reference (Krux)

Krux was used as the content/ordering reference for miniscript review UX.

- repository: `/home/doug/code/clones/krux`
- source files reviewed:
  - `src/krux/pages/home_pages/home.py`
  - `src/krux/pages/home_pages/wallet_descriptor.py`
  - `src/krux/pages/home_pages/miniscript_indenter.py`
  - simulator sequences (`sign-psbt.txt`, `wallet-descriptor-wsh.txt`)

**Important:** the relevant behavior has already been extracted into explicit, step-by-step requirements in `0060-review-ui-and-change-detection.md`.

Implementers should follow those explicit steps directly; re-reading Krux is optional and for provenance only.

Adaptation rule remains:

- preserve Krux content/order semantics,
- render using PicoSigner-native touch UI and `docs/ui-guide.md` conventions.

---

## Why this sequence

The gaps are coupled. Safe delivery requires:

1. Wallet descriptor model foundation.
2. P2WSH ownership/hash verification.
3. Miniscript branch-satisfaction planner.
4. P2WSH ECDSA signing integration.
5. Review model + UI for script semantics.
6. P2WSH change detection.
7. Exhaustive fixtures/hardening.

---

## Global constraints (apply to every plan)

- Respect crate boundaries in `docs/architecture.md`.
- Keep security invariants in `docs/security.md`:
  - no secret logging/exfiltration,
  - preserve review→sign digest binding.
- Validation must match `docs/testing.md`:
  - `just test` = `fmt-check` + `lint` (clippy) + `test-host` + `check-embedded`; all four must pass.
  - `cargo fmt --all` and `cargo clippy` must be clean before any PR merges, not only before the final milestone.
- `no_std` compatibility:
  - all code in `wallet/*` and `ui/*` must compile `no_std`; `std` is available only under the `host` feature flag.
  - use `heapless` collections or the crate's existing `alloc` strategy; never `std::collections` or `std::string::String` directly in wallet/ui modules.
- Watch memory:
  - no new full-screen buffers,
  - heap impact of miniscript parsing/satisfaction must be measured with `just size`,
  - **scan-enter invariant**: the heap used when entering a scan must remain near zero; any `PolicyModel`, `BranchDescriptor`, or other miniscript allocation that is live across a screen transition violates this. Drop or shrink before the scan gate.
- Pre-existing `ReviewWarning` rendering gap (security.md finding #3):
  - `ReviewWarning` variants are currently **defined but never rendered** in the UI; warnings silently evaporate.
  - Any plan that adds new `ReviewWarning` variants must also verify (or establish) that the rendering path exists; otherwise the new warnings have no effect. See 0060 for the activation requirement.

---

## Code layout targets

### Wallet crate

Add modules progressively:

- `wallet/src/miniscript_policy.rs`
- `wallet/src/miniscript_ownership.rs`
- `wallet/src/miniscript_satisfy.rs`

Extend:

- `wallet/src/descriptor.rs`
- `wallet/src/review.rs`
- `wallet/src/sign.rs`
- `wallet/src/lib.rs`

### App/UI crate

- `ui/src/lib.rs` — **`Screen` enum** (required first step for every new screen, per `architecture.md` "Adding a screen" step 1)
- `picosigner/src/app/mod.rs`
- `picosigner/src/layout.rs`
- `picosigner/src/screens.rs`
- `picosigner/src/touch.rs`
- `picosigner/src/dispatch.rs`

### Emulator

- `emulator/src/scenes.rs`
- `emulator/fixtures/` (new miniscript PSBT fixtures)

### Board/storage

- `rp2350-2inch-bsc/src/lib.rs` if descriptor storage cap must change.

---

## Milestones in this folder

- `0010-descriptor-wallet-model.md`
- `0020-descriptor-subset-and-policy-parser.md`
- `0030-p2wsh-ownership-verification.md`
- `0040-miniscript-satisfaction-planner.md`
- `0050-p2wsh-signing-integration.md`
- `0060-review-ui-and-change-detection.md`
- `0070-test-fixtures-and-rollout.md`
- `0080-emulator-first-validation.md`

Recommended execution order:

- implement `0010` → `0060`,
- perform emulator-first validation using `0080`,
- complete hardening/matrix closure in `0070`.

---

## How to find and execute the next step

Follow this algorithm exactly when asked to "execute the next step":

1. Open `0090-implementation-checklist.md`.
2. Scan top-to-bottom. Find the **first phase** that has at least one `- [ ]` item that is not the size-gate line (size gates require a human to run `just size` and record a number — skip them when determining "next").
3. Note the phase number (e.g., Phase 1, Phase 2).
4. Open the corresponding microplan file (e.g., `0010-descriptor-wallet-model.md` for Phase 1).
5. Inside the microplan, find the **Implementation checklist** section. Find the first unchecked `- [ ]` item.
6. That item (and the other unchecked items in the same **commit slice** as defined under "Commit slicing") is the next step to execute.
7. Before writing any code, **read every file listed under "Files to modify"** (or the equivalent section) in the microplan so you understand the existing structure.
8. Implement the commit slice. When done:
   - Run `cargo fmt --all` and `cargo clippy`.
   - Run `just test` (or the targeted subset named in the microplan).
   - Tick every completed item in the microplan's "Implementation checklist" and "Acceptance criteria".
   - Tick the same items in `0090-implementation-checklist.md`.
   - If `just size` is required by the microplan's size-gate, run it, record the delta, and tick that item too.
   - If your implementation differs from the plan, add a `> Plan drift: <reason>` blockquote in the microplan.
9. Stage the changes. Do **not** combine multiple commit slices into one staged batch.

**What counts as a "step"**: one commit slice as defined in the active microplan's "Commit slicing" section. If the microplan has no commit slicing section, one logical group of related checklist items is one step.

---

## Definition of done for full miniscript support

All must be true:

- [ ] Supported miniscript P2WSH descriptors can be imported and persisted.
- [ ] Owned keys are matched via origin/path/key verification.
- [ ] Witness script hash commitment is enforced.
- [ ] Branch selection/satisfaction is deterministic and reject-on-ambiguity.
- [ ] Review shows policy/branch/keys/timelock before approval.
- [ ] P2WSH change detection works for descriptor wallets.
- [ ] Full negative/positive fixture matrix passes.
- [ ] `just test` passes; any golden updates reviewed deliberately.

---

## Agent execution rules (program-level)

These apply before starting any milestone and throughout the program:

1. **Read the relevant microplan in full before writing any code.** Each plan in this folder has an "Implementation checklist" and "Agent execution rules" section — follow them.
2. **Execute milestones in order**: `0010` → `0020` → `0030` → `0040` → `0050` → `0060` → emulator validation (`0080`) → hardening (`0070`). Do not start a milestone until its predecessor's acceptance criteria are all checked.
3. **After every commit**, update checkboxes in both the active microplan and `0090-implementation-checklist.md`. Do not leave completed items unchecked in either file.
4. **Run `just size`** at every size-gate noted in the microplan and record the delta in the plan before marking that item done.
5. **Plan drift**: if your implementation differs from the microplan spec, add a `> Plan drift: <reason>` blockquote in the relevant section of **that microplan file** in the same commit.
6. **Never merge a phase** unless its exit criteria in `0090` are fully checked.
7. **`just test` must pass** before any PR is considered ready.
8. **Security non-negotiables** (from `docs/security.md` and global constraints above):
   - Never log or transmit entropy, mnemonics, seeds, xprvs, full PSBTs, or signatures.
   - Preserve the review→sign digest binding — do not alter the digest recheck path.
   - New `ReviewWarning` variants must be rendered; never leave silently-discarded variants.
   - `no_std` compatibility in `wallet/` and `ui/` must be verified with `just check-embedded`.
9. **Stop-the-line conditions** (from `0090`): if any are true, stop and fix before continuing:
   - A warning path allows signing anyway under strict policy.
   - A branch-selection ambiguity is auto-resolved silently.
   - Script-hash commitment is bypassable.
   - Existing Taproot/P2WPKH tests regress.
   - BSS growth indicates a memory regression.

