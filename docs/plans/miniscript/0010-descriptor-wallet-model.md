# 0010 — Descriptor wallet model foundation

## Objective

Create a safe, explicit wallet-session model for **custom descriptors** so later milestones can add miniscript/P2WSH signing without abusing legacy BIP49/84/86 assumptions.

This milestone is intentionally non-signing: it only builds model + parsing + cache plumbing.

---

## Why this comes first

Current code path is hard-coded around:

- `WalletKind::{Bip39,Frost}` and
- `AccountType::{NestedSegwit,NativeSegwit,Taproot}`.

That model cannot represent:

- custom descriptor identity,
- arbitrary key sets/origins,
- custom change policy.

If we skip this and jump to signing, all later logic will branch on fragile string checks and hidden assumptions.

---

## Architecture changes

### New conceptual type split

Introduce a policy model that separates **wallet secret** from **spend policy**:

- seed/passphrase/network = private state
- descriptor policy = public state

### `wallet/src/lib.rs`

Add:

- `pub enum WalletPolicyKind { Legacy(LegacyPolicy), Custom(CustomDescriptorPolicy) }`
- `pub struct LegacyPolicy { pub kind: WalletKind, pub account_type: AccountType }`
- `pub struct CustomDescriptorPolicy { pub descriptor: String, pub fingerprint: [u8; 4] }`

Add to `WalletSession`:

- `policy_kind: WalletPolicyKind`

Do **not** remove old fields in first commit if it risks churn. Migrate incrementally:

1. Add new field.
2. Keep old fields temporarily.
3. Switch callers to new accessors.
4. Remove obsolete fields in a cleanup commit.

### New error variants

In `WalletError` add (fail-closed semantics):

- `UnsupportedDescriptor`
- `UnsupportedDescriptorFeature`
- `DescriptorCanonicalization`
- `DescriptorOwnershipAmbiguous`

Keep existing `WalletError::Descriptor` for legacy parsing compatibility; do not overload it for new failure classes.

---

## Parser/canonicalization plan

### `wallet/src/descriptor.rs`

Add a parser entrypoint for custom descriptors:

- `parse_custom_descriptor_for_cache(descriptor: &str, network: Network) -> Result<CustomDescriptorPolicy, WalletError>`

Implementation requirements:

1. Require checksum (`raw#checksum`).
2. Verify checksum using existing miniscript checksum helper.
3. Parse descriptor into miniscript descriptor AST.
4. Re-serialize to canonical string.
5. Recompute checksum.
6. Require exact full-string equality with supplied descriptor.
   - reject non-canonical spacing/reordering variants.
7. Reject unsupported top-level wrappers for now:
   - accept only `wsh(...)` in this milestone.
   - reject `sh(wsh(...))`, `tr(...)`, or bare script descriptors in this path.
8. Confirm network compatibility of embedded xpub prefixes.

Fingerprint extraction rule (temporary, tightened in 0020):

- derive a deterministic “wallet signer fingerprint candidate” from key origins present in descriptor;
- if multiple distinct fingerprints are present and none can be marked “our key” deterministically, return `DescriptorOwnershipAmbiguous`.

---

## WalletSession construction/restore changes

### New constructor

Add:

- `from_custom_descriptor(entropy, network, descriptor, passphrase) -> Result<Self, WalletError>`

Behavior:

1. Normalize passphrase exactly as current code does.
2. Parse descriptor via `parse_custom_descriptor_for_cache`.
3. Build `WalletSession` with `policy_kind = Custom(...)`.
4. Set descriptor export cache to the exact canonical descriptor.

### Restore from descriptor cache

Modify:

- `from_descriptor_cache`
- `from_descriptor_cache_with_passphrase`

Flow:

1. Verify tag (unchanged: entropy + network + passphrase + descriptor bytes).
2. Try legacy parser first (`parse_cached_descriptor`).
3. If legacy fails, try custom parser.
4. Build session from whichever parser succeeds.
5. If both fail, return `UnsupportedDescriptor`.

### Accessor semantics

Audit and define behavior explicitly:

- `export()`:
  - legacy: unchanged.
  - custom: returns stored descriptor + fingerprint.
- `account_type()`:
  - legacy: unchanged.
  - custom: return error via new `account_type_opt()` API or preserve old method only for legacy call sites.
- `derive_address()`:
  - custom: return `PolicyRejected` for now (implemented in 0060).

Important: avoid “fake” account type values for custom policies.

---

## App/storage integration

### `picosigner/src/app/mod.rs`

No new UI yet. Only ensure cached custom descriptor wallets can:

- boot,
- load,
- open descriptor export screen,
- logout,

without panics or invalid transitions.

### Descriptor size limit check

`rp2350-2inch-bsc::MAX_DESCRIPTOR_BYTES` is `192` today.

Before changing constants, add a host test that asserts realistic miniscript descriptors (including long checksums/origins) fit current bound. If not:

- raise limit minimally (example 256/320),
- keep struct packing impact documented,
- run `just size` and record delta.

---

## Tests (required in this milestone)

Add unit tests in `wallet/src/lib.rs` test module:

1. `custom_descriptor_cache_roundtrip_ok`
2. `custom_descriptor_cache_wrong_passphrase_rejected`
3. `custom_descriptor_cache_mutation_rejected`
4. `custom_descriptor_checksum_missing_rejected`
5. `custom_descriptor_noncanonical_string_rejected`
6. `legacy_cache_roundtrip_unchanged` (regression)

Add one integration-style app test (in `picosigner/src/app/mod.rs` tests):

- app loads a stored custom descriptor cache and reaches `Screen::Home`.

---

## Commit slicing

1. **Commit A**: type additions + error variants + dead-code-free scaffolding.
2. **Commit B**: parser + canonicalization + tests.
3. **Commit C**: cache restore support + app plumbing.
4. **Commit D**: optional descriptor-byte-limit adjustment.

---

## Acceptance criteria

- Legacy wallet behavior unchanged.
- Custom descriptor session round-trips through cache + passphrase validation.
- Non-canonical or ambiguous custom descriptors rejected.
- No signing path changes yet.
- `cargo fmt --all` and `cargo clippy` clean.
- `just size` run and delta recorded (new types add BSS; document the number).
- `just test` passes.
