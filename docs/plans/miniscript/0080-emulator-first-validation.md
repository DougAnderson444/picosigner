# 0080 — Emulator-first miniscript validation plan

## Objective

Provide a concrete emulator-first workflow to exercise the new miniscript review/signing flow before hardware testing.

This is the first operational validation pass after implementing `0010`–`0060`, and before final rollout hardening in `0070`.

---

## Why this exists

You specifically want to try the new flow in the emulator first. This plan makes that path explicit so implementation teams do not guess:

- where fixtures go,
- how to launch emulator with deterministic files,
- what to inspect on-screen,
- how to confirm signatures were produced.

---

## Prerequisites

- `0010`–`0060` implemented (or enough for end-to-end UI/sign path).
- A deterministic miniscript fixture set (from `0070` draft list), at minimum:
  - happy-path keyC miniscript PSBT,
  - one failing fixture (e.g., `older` mismatch).
- Emulator build dependencies installed (`libsdl2-dev`).

---

## File placement convention

Use emulator fixtures so tests and manual runs share data:

- `emulator/fixtures/miniscript-keyc-happy.psbt`
  - descriptor target: `wsh(or_d(sortedmulti(2,A,B,C),and_v(v:pk(C),older(4320))))`
- `emulator/fixtures/miniscript-older-mismatch.psbt`
- `emulator/fixtures/miniscript-script-hash-mismatch.psbt`

Manual runtime files (gitignored) may be copied to:

- `emulator/input.psbt`
- `emulator/signed.psbt`

---

## Emulator run modes

## Mode A: interactive default

- Launch: `just emulate`
- Scanner path reads `emulator/input.psbt`.
- Signed output written to `emulator/signed.psbt`.

Use this for quick iterative UI checks.

## Mode B: explicit file paths (recommended for repeatability)

- Launch with paths:
  - `just emulate --input /tmp/miniscript.psbt --output /tmp/miniscript-signed.psbt --state /tmp/picosigner-miniscript-state`

Use this to avoid stale state/fixture confusion.

---

## Emulator-first test script (manual)

## Step 1 — clean deterministic state

- Remove previous state/output files (or use fresh `/tmp` paths).
- Start emulator and load/create the wallet that matches fixture key origins.
- Ensure backup gating is completed so signing screens are reachable.

## Step 2 — happy-path miniscript review flow

- Put happy fixture at input path.
- Trigger `SCAN PSBT`.
- Verify review sequence appears in required order from `0060`:
  - descriptor-context warnings (if applicable),
  - path/policy/fingerprint warnings (if applicable),
  - summary page,
  - policy pages (branch + keys + timelock),
  - change verification page.
- Confirm sign is blocked until required pages are reviewed.
- Hold-to-sign and confirm transition to signed/export state.

## Step 3 — signed output verification (host-side)

- Confirm output file exists.
- Parse signed PSBT in host test helper (or temporary script) and assert:
  - expected input contains new partial signature(s),
  - signature count matches selected branch requirements,
  - no foreign input signatures added.

## Step 4 — negative fixture: timelock mismatch

- Swap input to `older` mismatch fixture.
- Repeat scan/review.
- Verify warning/error state explains rejection.
- Verify signing does not produce new signatures.

## Step 5 — negative fixture: script-hash mismatch

- Swap input to script-hash-mismatch fixture.
- Verify flow rejects before signing and output remains unsigned.

---

## Golden/scenes alignment

After interactive flow works, ensure deterministic scene coverage:

- Add scene(s) for miniscript review pages in `emulator/src/scenes.rs`.
- Add scene(s) for rejection/warning pages.
- Update golden baselines only for intentional final UI.

Commands:

- `just test` (should fail if goldens not updated intentionally)
- `just bless` then review diffs carefully

---

## Emulator-specific acceptance checklist

- [ ] Happy fixture reaches full review and signs successfully.
- [ ] Review gating blocks signing until all required pages seen.
- [ ] Policy page content matches planner output (branch/keys/timelock) for the exact sortedmulti+keyC descriptor.
- [ ] Timelock mismatch fixture cannot be signed.
- [ ] Script-hash mismatch fixture cannot be signed.
- [ ] Signed output contains expected miniscript partial signatures only.
- [ ] New review/sign screens are covered by deterministic scenes.

---

## Debugging notes (emulator loop)

If behavior diverges:

1. Validate wallet descriptor context loaded matches fixture key origins.
2. Validate fixture network matches current emulator wallet network.
3. Print only non-secret diagnostics (input index, warning enums, branch IDs).
4. Re-run with fresh state path to avoid cache confusion.

Never print full PSBT, signatures, or private key material.

---

## Handoff to hardware

Once emulator checklist passes:

- proceed to `0070` full validation/hardening,
- then run hardware sanity checks for touch ergonomics and readability.
