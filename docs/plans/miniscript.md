# Signing Miniscript Transactions 

## Current capability

The project can currently sign:

- BIP49 nested SegWit P2SH-P2WPKH inputs.
- BIP84 native SegWit P2WPKH inputs.
- BIP86 Taproot key-path spends.
- Taproot script-path signatures when the PSBT supplies matching leaf hashes.

The miniscript dependency is mostly present for descriptor parsing/checksum support and a host-only key-map test. It is not used to parse or evaluate arbitrary miniscript descriptors during signing.

## What works for keyC

For a descriptor such as:

```text
wsh(or_d(multi(2,xpubA,xpubB),and_v(v:pk(xpubC),older(4320))))
```

the device could potentially sign as keyC if:

1. The wallet session contains the seed corresponding to xpubC.
2. The PSBT contains the P2WSH witness script.
3. The PSBT contains a valid BIP32 origin and derivation path for keyC.
4. The derived public key matches the key in the witness script.
5. The miniscript branch is satisfiable and the PSBT witness data is complete.
6. The signer computes the ECDSA sighash and adds a partial signature.

The existing generic ECDSA branch is not sufficient. It only handles P2WPKH and P2SH-P2WPKH:

- It requires `account_type` to be `NestedSegwit` or `NativeSegwit`.
- It derives only the wallet’s fixed BIP49/BIP84 account path.
- It uses `p2wpkh_signature_hash`.
- It does not inspect `witness_script`.
- It does not evaluate miniscript satisfaction.
- It does not support P2WSH.

The Taproot branch is also unrelated: it handles Taproot key/script spends and Schnorr signatures, not P2WSH ECDSA multisig/miniscript.

## Main gaps

### 1. No arbitrary descriptor wallet model

`WalletSession` only models:

- A BIP49 account.
- A BIP84 account.
- A BIP86 account.
- A FROST Taproot account.

It exports only `sh(wpkh(...))`, `wpkh(...)`, or `tr(...)`. It cannot currently persist or restore a custom descriptor containing xpubA, xpubB, and xpubC.

### 2. No P2WSH ownership lookup

The signer has no logic for:

- Reading `psbt.inputs[i].witness_script`.
- Parsing that script as miniscript.
- Matching keyC’s origin and derived key against the script.
- Verifying that the script hash equals `witness_utxo.script_pubkey`.
- Deriving keyC from the PSBT origin path.

The existing `bip32_derivation` loop is limited to P2WPKH metadata and fixed BIP49/BIP84 paths.

### 3. No miniscript satisfaction

For keyC’s branch:

```text
and_v(v:pk(xpubC),older(4320))
```

the signer would need to construct the witness stack for the selected branch, including:

- The keyC signature.
- The relative-locktime sequence requirement.
- The correct branch-discriminator witness stack for `or_d`.

The PSBT does not contain enough information to infer this safely unless the signer parses the witness script and computes the satisfaction itself.

### 4. No script semantics review

The review UI currently reports only:

- Input count.
- Output count.
- Fee.
- Outgoing amount.
- Whether outputs are verified change.
- Generic sighash/prevout warnings.

It does not show:

- The miniscript policy.
- The selected branch.
- The required signatures.
- The timelock.
- The P2WSH script hash.
- Whether keyC is actually one of the script keys.

This is a significant security gap: the user could approve a transaction without seeing the policy being satisfied.

### 5. No P2WSH change verification

Change detection only understands P2WPKH and P2TR. A P2WSH output would currently be reported as non-change unless custom descriptor/script verification is added.

### 6. The miniscript test is not signing support

`miniscript_key_lookup_respects_descriptor_path_and_origin()` only verifies that the miniscript key-map library resolves a BIP32 origin and rejects a sibling path. It does not:

- Parse a P2WSH descriptor.
- Derive a private key.
- Sign a PSBT.
- Construct a witness.
- Verify the script hash.

## What would be needed

A practical implementation would require:

1. **Custom descriptor import**
   - Parse and validate a P2WSH descriptor.
   - Store only public descriptor metadata plus the seed.
   - Bind the descriptor to the wallet cache.
   - Reject unsupported miniscript features or ambiguous policies.

2. **P2WSH ownership verification**
   - Parse `witness_script`.
   - Verify `SHA256(witness_script) == witness_utxo.script_pubkey` P2WSH hash.
   - Match keyC’s origin/fingerprint/path against the seed.
   - Derive and verify the exact public key in the script.

3. **Miniscript parsing and satisfaction**
   - Parse the script into a miniscript descriptor.
   - Determine the satisfiable branch.
   - Construct the witness stack for keyC.
   - Enforce `older(4320)` and sequence requirements.
   - Reject malformed or ambiguous satisfactions.

4. **ECDSA signing**
   - Compute the P2WSH BIP143 sighash.
   - Sign with keyC’s derived private key.
   - Add the signature to `partial_sigs` or the final witness as appropriate.
   - Verify the signature before export.

5. **Review support**
   - Display the policy or a concise human-readable summary.
   - Show keyC, the selected branch, and the timelock.
   - Verify and display P2WSH change outputs.
   - Reject policies that cannot be reviewed safely.

6. **Tests**
   - PSBT fixture for the exact descriptor.
   - keyC-only signing.
   - Wrong script hash.
   - Wrong key origin.
   - Wrong derivation path.
   - `older(4320)` sequence mismatch.
   - Alternative branch selection.
   - Final witness consensus verification.

## Inspiration 

There's no need to reinvent the wheel. Krux is a project written for different hardware but already supports arbitrary miniscript signing. It has an existing user experience that can be used as inspiration for the review UI. The Krux codebase is open source and can be referenced for implementation ideas.

Use Krux's screen flow as the content spec (what to show, what order, what to confirm) but render it as touch UI instead of button pages. The 320×480 screen means you can show the full or_d(multi(2,…), and_v(v:pk, older(4320))) tree in 2–3 screens instead of 8+ tiny pages.

## Bottom line

The project has the cryptographic primitives and a PSBT parser, but it does not currently have a generic miniscript/P2WSH signing path. The existing miniscript reference test is only a key lookup experiment.

As the code stands, keyC cannot be used to sign this descriptor. The required work is substantial: custom descriptor support, P2WSH script verification, miniscript satisfaction, witness construction, and a much stronger review UI.

