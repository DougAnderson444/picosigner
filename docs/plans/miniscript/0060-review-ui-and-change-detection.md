# 0060 — Review UX for miniscript + P2WSH change detection

## Objective

Expose script semantics to users before approval and extend change detection to descriptor/miniscript wallets.

This milestone closes the major “blind approval” gap.

---

## UX content source

Use Krux flow content/order as a reference baseline, especially:

- warnings before signing,
- policy visibility when descriptor context matters,
- stepwise review progression.

But implement with PicoSigner touch conventions:

- shared confirmation footer rules from `docs/ui-guide.md`,
- geometry centralized in `layout.rs`,
- dispatch in one place (`dispatch.rs`).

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
