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

## Implementation pseudocode blocks (for direct coding)

These pseudocode blocks are normative for sequence/order and gating behavior.

### 1) Signing review state machine pseudocode

```text
fn start_signing_flow(psbt_bytes):
    // Gate 0: descriptor context warning
    if wallet_policy != singlesig && descriptor_context_missing:
        show_warning("Descriptor not loaded; some checks unavailable")
        if user_declines():
            return Cancelled

    show_loading("Loading…")
    parsed = parse_psbt(psbt_bytes) ? else return Error

    // Gate 1: post-load warnings in required order
    if has_path_mismatch(parsed, wallet_context):
        show_warning(path_mismatch_message(parsed, wallet_context))
        if user_declines():
            return Cancelled

    if descriptor_context_missing && wallet_policy != singlesig:
        show_policy_fallback(parsed)  // concise policy summary from parsed policy
        if user_declines():
            return Cancelled

    if fingerprint_metadata_normalized(parsed):
        show_warning("Fingerprint metadata was incomplete and normalized")
        if user_declines():
            return Cancelled

    show_loading("Processing…")
    review = wallet.review(parsed_bytes) ? else return Error

    // Gate 2: processing warnings in required order
    if review.has_unverified_input_amounts:
        show_warning("Unverified input amounts; displayed fee may be understated")
        if user_declines():
            return Cancelled

    if review.has_distant_change_index:
        show_warning(distant_index_message(review))
        if user_declines():
            return Cancelled

    if review.fee_percent >= HIGH_FEE_THRESHOLD_PERCENT:
        show_warning(high_fee_message(review.fee_percent))
        if user_declines():
            return Cancelled

    // Build page model before rendering UI sequence
    pages = build_review_pages(review)
    app.review_pages = pages
    app.review_page_index = 0
    app.review_progress = unseen_for_all_pages(pages)
    navigate(Screen::Review)
```

### 2) Review paging + sign gating pseudocode

```text
fn on_review_next_page():
    mark_page_seen(app.review_page_index)
    if app.review_page_index + 1 < app.review_pages.len:
        app.review_page_index += 1
    redraw()

fn on_review_prev_page():
    if app.review_page_index > 0:
        app.review_page_index -= 1
    redraw()

fn can_enter_sign_screen():
    return all_required_pages_seen(app.review_progress)

fn on_sign_tap_or_hold_start():
    if !can_enter_sign_screen():
        show_warning("Review all pages before signing")
        return
    navigate(Screen::Sign)

fn on_sign_hold_confirmed():
    // existing strict flow remains:
    // 1) app mark outputs reviewed
    // 2) wallet.sign with StrictSigningPolicy
    // 3) digest recheck in wallet.sign
    return sign_after_hold()
```

### 3) Descriptor load/review pseudocode

```text
fn load_descriptor_context(source):
    raw = load_descriptor_data(source) ? else return Cancelled
    show_loading("Processing…")

    parsed = parse_descriptor(raw) ? else return Error

    mismatch = compare_descriptor_requirements_with_wallet(parsed, current_wallet)
    if mismatch.exists:
        show_mismatch_delta(
            policy_from=current_wallet.policy,
            policy_to=parsed.required_policy,
            network_from=current_wallet.network,
            network_to=parsed.required_network,
            script_from=current_wallet.script_type,
            script_to=parsed.required_script_type,
        )
        if user_declines_change_wallet_context():
            return Cancelled
        switched_wallet = rederive_wallet_context_for(parsed.requirements) ? else return Error
    else:
        switched_wallet = current_wallet

    if !parsed.can_determine_change_address:
        show_warning("Could not determine change address")
        if user_declines():
            return Cancelled

    descriptor_pages = build_descriptor_attribute_pages(parsed, switched_wallet)
    show_descriptor_attribute_pages(descriptor_pages)
    if user_confirms_load():
        set_wallet_descriptor_context(switched_wallet, parsed)
        show_success("Descriptor loaded")
```

### 4) Descriptor attribute page builder pseudocode

```text
fn build_descriptor_attribute_pages(parsed, wallet_ctx):
    // Stable key labels based on deterministic order from parser
    // Example labels: A, B, C
    pages = []

    for key in parsed.keys:
        page = new_page()
        page.add("Key label", key.label)                // A/B/C
        page.add("Fingerprint", key.fingerprint_or_unknown)
        page.add("Origin path", key.origin_or_unknown)
        page.add("Xpub", truncate_for_screen(key.xpub))

        if key.belongs_to(wallet_ctx):
            page.highlight("Key label")
            page.highlight("Fingerprint")

        if key.is_unused_tap_internal_key:
            page.mute("Key label")
            page.add("Note", "Provably unspendable")

        pages.push(page)

    if parsed.is_miniscript:
        pages.extend(build_policy_text_pages(parsed.policy_text_lines))

    return paginate(pages)
```

### 5) Miniscript formatting pseudocode (deterministic)

```text
fn format_policy_tree(policy_expr, width_cols):
    tree = parse_into_parenthesis_tree(policy_expr)

    // Rendering rules mirroring plan requirements
    lines = render_tree_with_indent(tree)
    lines = merge_closing_paren_only_lines(lines)
    lines = hard_wrap_each_line(lines, width_cols)

    // Determinism invariants
    assert(format_policy_tree(policy_expr, width_cols) == lines)
    assert(no_line_is_only_closing_parens(lines))

    return lines
```

### 6) P2WSH change classification pseudocode

```text
fn classify_change_outputs(review_ctx):
    for (index, output) in review_ctx.outputs:
        if output.matches_verified_legacy_change():
            mark_change(index, Verified)
            continue

        expected = derive_expected_descriptor_change_scripts(
            descriptor_context=review_ctx.descriptor_context,
            branch_set=review_ctx.allowed_change_branches,
            index_window=review_ctx.change_index_window,
        )

        if output.script_pubkey in expected:
            mark_change(index, Verified)
        else:
            mark_change(index, NotChange)
            if output.looks_like_wallet_family_but_unproven:
                add_warning(UnverifiedChange)

    return change_summary
```

### 7) Dispatch action mapping pseudocode (touch UI)

```text
HoldAction additions:
    ReviewNext
    ReviewPrev
    ReviewJumpSummary
    ReviewJumpPolicy(input_index)

action_at(Screen::Review, x, y):
    if in_next_region(x,y): return ReviewNext
    if in_prev_region(x,y): return ReviewPrev
    if swipe_left: return ReviewNext
    if swipe_right: return ReviewPrev
    if in_sign_region(x,y): return Sign

dispatch(...):
    ReviewNext -> on_review_next_page()
    ReviewPrev -> on_review_prev_page()
    Sign tap/hold -> only if can_enter_sign_screen()
```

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

> **Screen registration (required first).** Before any drawing or touch code, add the new `Screen` variant(s) to the enum in **`ui/src/lib.rs`**. This is step 1 of the "Adding a screen" checklist in `architecture.md` and is easy to forget because the file is not in the app crate.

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

No literal coordinate duplication in `screens.rs`/`touch.rs`. Follow the `Widget` trait pattern from `architecture.md` for any interactive element: widgets are plain stack values, allocate nothing, and expose `set_bounds`/`bounds`/`hit`/`draw`. Do not introduce new bespoke raw `Rect` literals in `screens.rs` or `touch.rs` for elements that could be `Widget`-driven.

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

**Footer rule**: use the shared `draw_footer_action` primitive for all new confirmation footers — do not add a bespoke footer renderer. Per `docs/ui-guide.md`, all three footer styles share one primitive.

**Icon assignment for review navigation**:
- Left action area (back/cancel): X icon when returning to Home or cancelling the review flow; `<` chevron when returning to the previous review page.
- Right action area (advance/confirm): checkmark icon + `Confirm` label for final approval; use next-page affordance (swipe or explicit tap target) for intra-review paging — do not repurpose the hold-confirm footer for page navigation.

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

**Golden determinism rule** (`docs/testing.md`): scenes must not depend on the wall clock, the RNG, or any file outside `emulator/fixtures/`. The test harness renders every scene twice and compares the two outputs byte-for-byte; any non-determinism fails immediately. Load all fixture PSBTs from committed paths, never from the gitignored `emulator/input.psbt`.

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

## ReviewWarning rendering — required activation

`security.md` finding #3 notes that `ReviewWarning` variants are currently **defined but never rendered**. New miniscript warning variants added in 0030 and earlier have no visible effect until the rendering path is live.

This milestone must activate warning rendering:

- identify the render site (or add one) where `review.warnings` is iterated and each variant is shown to the user before the sign gate,
- ensure all existing variants (`UnknownInput`, `UnverifiedChange`, `NetworkMismatch`) produce a visible warning page or indicator,
- ensure all miniscript-specific variants added in 0030 (`ScriptHashMismatch`, `MissingWitnessScript`, `KeyOriginMismatch`, `PolicyUnsupported`) are covered by the same rendering path.

If any variant cannot be rendered in this milestone, it must be explicitly removed or marked `#[allow(dead_code)]` with a tracking comment — do not leave silently-discarded warnings.

---

## Implementation checklist

### Screen registration (do this first)

- [ ] Add all new `Screen` variant(s) to `ui/src/lib.rs` before any drawing or touch code (architecture.md step 1).

### Wallet review model (`wallet/src/lib.rs`, `wallet/src/review.rs`)

- [ ] Add `InputPolicyReview` type with required fields.
- [ ] Add `policy_summaries: Vec<InputPolicyReview>` to `PsbtReview`.
- [ ] Add `descriptor_change_outputs: Vec<usize>` to `PsbtReview`.
- [ ] Populate new fields using modules from 0020–0040.
- [ ] Add `PolicyUnsupported` warning to `ReviewWarning` if not already present.

### App state (`picosigner/src/app/mod.rs`)

- [ ] Add review pagination fields: current page index, total pages, mode, seen-pages tracking.
- [ ] Back navigation remains predictable.

### Layout geometry (`picosigner/src/layout.rs`)

- [ ] Add named rects for: policy page body, page-nav touch targets, warning blocks.
- [ ] No coordinate literals duplicated in `screens.rs` or `touch.rs`.

### Rendering (`picosigner/src/screens.rs`)

- [ ] Render existing recipient/fee summary page (unchanged or extended).
- [ ] Render per-input policy page: script hash, policy tree lines, branch, keys, `older(n)` + sequence status.
- [ ] Render change verification summary page.
- [ ] All new confirmation footers use `draw_footer_action` — no bespoke footer renderer.
- [ ] Left action area: X (cancel flow) or `<` (prev page). Right action area: checkmark+Confirm (final) or next-page affordance (paging).

### Touch (`picosigner/src/touch.rs`)

- [ ] Add actions for review paging (tap/swipe left-right).
- [ ] Geometry read from `layout.rs`; no duplicate rect literals.

### Dispatch (`picosigner/src/dispatch.rs`)

- [ ] Handle `ReviewNext`, `ReviewPrev`, `ReviewJumpSummary`, `ReviewJumpPolicy` actions.
- [ ] `Screen::Sign` only reachable after all required pages seen.
- [ ] Hold-confirm behavior for final sign unchanged.

### ReviewWarning rendering activation

- [ ] Identify or add render site iterating `review.warnings`.
- [ ] All existing variants (`UnknownInput`, `UnverifiedChange`, `NetworkMismatch`) produce visible output.
- [ ] All 0030 variants (`ScriptHashMismatch`, `MissingWitnessScript`, `KeyOriginMismatch`, `PolicyUnsupported`) covered.
- [ ] Any variant that cannot be rendered is explicitly removed or annotated `#[allow(dead_code)]` with tracking comment.

### P2WSH change detection (`wallet/src/review.rs`)

- [ ] Derive expected P2WSH change scripts from loaded descriptor policy.
- [ ] Compare output `script_pubkey` to expected change derivations.
- [ ] Uncertain outputs marked non-change; `UnverifiedChange` warning added.
- [ ] Never auto-mark uncertain outputs as change.

### Emulator scenes (`emulator/src/scenes.rs`)

- [ ] Add deterministic scene for review policy page.
- [ ] Add scene for review policy page with timelock requirement.
- [ ] Add scene for review warning page (unsupported/ambiguous policy).
- [ ] Add scene for change-verification page.
- [ ] All scenes load fixtures from `emulator/fixtures/` only — never from gitignored `emulator/input.psbt`.
- [ ] Two-render determinism passes (`just test`).
- [ ] `just bless` run only for intentional visual changes; diffs reviewed manually.

### Tests

- [ ] Wallet review model: new fields and warning propagation tests.
- [ ] App dispatch: sign blocked until all required pages reviewed.
- [ ] Touch/action: page navigation tests.
- [ ] Golden images updated and green.

---

## Acceptance criteria

- [ ] User can inspect miniscript branch/key/timelock context before signing.
- [ ] Review gating requires policy pages traversal before sign hold.
- [ ] P2WSH change outputs verified when derivable; uncertain outputs not treated as change.
- [ ] `ReviewWarning` rendering path is live; no defined variant is silently discarded.
- [ ] New scenes/goldens cover review UX and pass two-render determinism check.
- [ ] `ui/src/lib.rs` Screen enum updated with all new variants.
- [ ] All new draw/touch code uses `layout.rs` geometry; no coordinate literals duplicated.
- [ ] `draw_footer_action` primitive used for all new footers; no bespoke footer renderer added.
- [ ] `cargo fmt --all` and `cargo clippy` clean.
- [ ] `just test` passes.

---

## Agent execution rules

When executing this milestone, the agent **must**:

1. Add `Screen` variants to `ui/src/lib.rs` **before** writing any draw or touch code.
2. Tick every finished item in the “Implementation checklist” and “Acceptance criteria” sections above as work is committed.
3. Run `just size` and document delta if BSS changes materially.
4. Update `docs/plans/miniscript/0090-implementation-checklist.md` in the same commit that completes the relevant work — tick every item that is now done, including tests and exit criteria.
5. If implementation differs from this plan, add a `> Plan drift: <reason>` blockquote in the relevant section of **this file** in the same commit.
6. Run `just bless` only after deliberately deciding a visual change is correct; review the diff before committing golden updates.
7. No duplicate coordinate literals between `screens.rs` and `touch.rs`; all geometry in `layout.rs`.
8. `draw_footer_action` for every new footer — no bespoke renderer.
