# 0060 — Review UX for miniscript + P2WSH change detection

## Objective

Expose script semantics to users before approval and extend change detection to descriptor/miniscript wallets.

This milestone closes the major “blind approval” gap.

---

## UX content source (explicit Krux-derived sequence)

This section converts Krux behavior into explicit PicoSigner requirements. It is intentionally concrete so implementation does not require re-reading Krux.

Implement with PicoSigner touch conventions:

- shared confirmation footer rules from `docs/ui-guide.md`,
- geometry centralized in `layout.rs`,
- dispatch in one place (`dispatch.rs`).

### A) Signing review flow sequence (derived from `krux/home.py::sign_psbt`)

Render review flow in this exact logical order:

1. **Pre-load descriptor warning**
   - Condition: wallet policy is not singlesig and descriptor context is missing/unloaded.
   - Message intent: “some checks cannot be performed”.
   - User action: explicit proceed/cancel gate.

2. **PSBT load**
   - Source can be QR or file (PicoSigner currently uses scan flow; retain that).
   - Show transient loading/progress state while parsing.

3. **Post-load warnings block (in order)**
   - Path mismatch warning:
     - Show wallet derivation vs PSBT derivation mismatch summary.
     - Proceed/cancel gate.
   - Missing descriptor policy visibility fallback:
     - If descriptor context missing, show parsed policy summary before continuing.
     - Proceed/cancel gate.
   - Missing/zero fingerprint normalization warning:
     - If applicable, warn user that PSBT metadata was incomplete and normalized.
     - Proceed/cancel gate.

4. **Processing summary stage**
   - Compute outputs + fee context.
   - Then warnings in order:
     - unverified input amounts warning (fee may be understated),
     - distant/change index warning,
     - high fee percentage warning.
   - Each warning is individually gated.

5. **Transaction content review pages**
   - First page: summary without addresses.
   - Following pages: input/output/change details with address highlighting.
   - User can step through all pages.

6. **Action menu equivalent (touch adaptation)**
   - Must support:
     - review again,
     - sign/export,
     - back/cancel.
   - PicoSigner adaptation: use touch footer and hold-to-sign where required; do not copy Krux button pages.

### B) Descriptor load/review flow sequence (derived from `krux/wallet_descriptor.py`)

When importing/loading descriptor context for review/signing:

1. Prompt user to load descriptor if missing and required for policy checks.
2. Load from QR/file source.
3. Parse + process descriptor data.
4. If policy/network/script mismatch exists:
   - present mismatch deltas clearly,
   - ask user whether to switch wallet context,
   - if accepted, re-derive context with required parameters.
5. If change address cannot be determined from descriptor:
   - warn explicitly,
   - ask “proceed anyway?”.
6. Before accepting loaded descriptor, show a **descriptor attributes review**:
   - key list (A/B/C labels for multisig/miniscript),
   - each key fingerprint (or unknown),
   - each key derivation origin/path,
   - xpub text (truncated/display-safe),
   - local wallet-owned keys highlighted.

### C) Miniscript policy text rendering behavior (derived from `krux/miniscript_indenter.py`)

For policy display in PicoSigner review screens:

- render policy as a tree-like, line-broken indented structure,
- keep deterministic formatting (same policy -> same lines),
- avoid lines consisting only of closing parentheses,
- wrap long lines by width,
- keep key labels stable (A/B/C) so policy text and key metadata screens refer to identical labels.

Do **not** copy Krux implementation verbatim; re-implement deterministic formatting in Rust with bounded allocations.

### D) Adaptation rule

Use Krux for content/order semantics only. Visual implementation must remain native PicoSigner touch UI and abide by footer/geometry consistency rules.

---

## Wallet review model extensions

### `wallet/src/lib.rs`

Extend `PsbtReview` with miniscript fields, for example:

- `policy_summaries: Vec<InputPolicyReview>`
- `descriptor_change_outputs: Vec<usize>`

`InputPolicyReview` minimum:

- `input_index`
- `script_type` (`P2WSH`)
- `policy_text_lines`
- `selected_branch`
- `required_keys`
- `required_timelock`
- `ownership_status`

### `wallet/src/review.rs`

Populate new fields using modules from 0020–0040.

If policy cannot be safely summarized:

- add warning `PolicyUnsupported` and keep strict policy rejection behavior.

---

## App/UI state updates

### `picosigner/src/app/mod.rs`

Add review pagination state for policy pages:

- current review page index,
- total pages,
- mode (`outputs summary` vs `policy detail`).

Ensure back navigation behavior remains predictable.

### `picosigner/src/layout.rs`

Add named rect/menu definitions for:

- policy page body region,
- page navigation touch targets (if explicit buttons used),
- warning blocks.

No literal coordinate duplication in `screens.rs`/`touch.rs`.

### `picosigner/src/screens.rs`

Add rendering for new review pages:

1. existing recipient/fee summary page,
2. per-input policy page(s):
   - script hash (shortened),
   - concise policy tree lines,
   - selected branch,
   - keys required (e.g. C only, or 2-of-2 A+B),
   - `older(n)` requirement and sequence status,
3. change verification page summarizing recognized/unrecognized change outputs.

### `picosigner/src/touch.rs`

Add actions for review page navigation (tap/swipe left-right) and maintain existing sign/back behavior.

### `picosigner/src/dispatch.rs`

Handle new actions and keep transitions deterministic:

- must review all required pages before `Screen::Sign` is allowed,
- enforce same hold-confirm behavior for final sign.

---

## P2WSH change detection

In `wallet/src/review.rs`, extend change detection:

- current logic handles P2WPKH + P2TR patterns.
- add descriptor-wallet script matching for P2WSH outputs:
  - derive expected script commitments from loaded descriptor policy,
  - compare output scriptPubKey to expected change branch/address derivation.

If uncertain:

- mark as non-change,
- add warning (`UnverifiedChange` or new granular warning).

Never auto-mark uncertain outputs as change.

---

## Emulator + golden scenes

### `emulator/src/scenes.rs`

Add deterministic scenes for:

- review policy page,
- review policy page with timelock requirement,
- review warning page (unsupported/ambiguous policy),
- review change-verification page.

Use stable fixture PSBTs in `emulator/fixtures/`.

Then update goldens deliberately (`just bless` later in implementation phase).

---

## Tests

- wallet review tests for new fields and warning behavior.
- app dispatch tests proving “cannot sign until all required pages reviewed.”
- touch/action tests for page navigation.
- golden image tests updated for intentional UI changes.

---

## Security notes

- Review output must reflect exactly what signer enforces.
- Never show policy text generated from unverified script data.
- If any input policy is unsupported/unreviewable, strict policy must block signing.

---

## Acceptance criteria

- User can inspect miniscript branch/key/timelock context before signing.
- Review gating requires policy pages traversal before sign hold.
- P2WSH change outputs can be verified when derivable; uncertain outputs are not treated as change.
- New scenes/goldens cover review UX.
- `just test` passes.
