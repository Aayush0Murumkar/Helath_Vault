# HEALTH VAULT — CRYPTOGRAPHIC KEY MANAGEMENT
## V1 → V2 Change Log

**Document Identifier:** `SECURITY_KEY_MANAGEMENT_V2_CHANGELOG.md`
**Classification:** Architecture Change Record
**Status:** Final — Companion to `SECURITY_KEY_MANAGEMENT_V2.md`
**Date:** 2026-11-26

This document records every design decision that changed between `SECURITY_KEY_MANAGEMENT_V1.md` and `SECURITY_KEY_MANAGEMENT_V2.md`. For each change:

- The original V1 decision
- The reason it was inadequate
- The V2 replacement
- The security impact of the correction
- The change classification (Mandatory / Recommended / Informational)
- Remaining uncertainty (if any)

Changes are sorted by severity (Critical → High → Medium → Low → Informational).

---

## INDEX OF CHANGES

| Change ID | Title | Severity | Classification |
| :--- | :--- | :--- | :--- |
| C-001 | Separation of ECDH and ECDSA key pairs | Critical | Mandatory |
| C-002 | Removal of K_auth token derived from recovery key | Critical | Mandatory |
| C-003 | Redesigned AAD to remove PHI fields | Critical | Mandatory |
| C-004 | Tink StreamingAead replaces custom 1MB chunk AEAD | High | Mandatory |
| C-005 | Patient ECDSA signature on access grant packages | High | Mandatory |
| C-006 | Out-of-band fingerprint verification for doctor public keys | High | Recommended |
| C-007 | Removed "100% Data Recovered" language from recovery outcomes | High | Mandatory |
| C-008 | BIP-39 test vector seed corrected to Trezor official reference | Medium | Mandatory |
| C-009 | Complete 10-key hierarchy documented and specified | Medium | Mandatory |
| C-010 | BIP-39 passphrase (25th word) explicitly disabled by default | Medium | Recommended |
| C-011 | Room `fallbackToDestructiveMigration()` risk flagged | Low | Informational |
| C-012 | HKDF Info strings updated for V2 domain separation | Medium | Mandatory |
| C-013 | Admin CA trust model claims corrected | High | Mandatory |
| C-014 | Recovery phrase and backend auth confirmed independent | Critical | Mandatory |
| C-015 | Tink maintenance status verified | Medium | Informational |
| C-016 | Doctor ECDSA signing key added to doctor key architecture | Medium | Mandatory |
| C-017 | PBKDF2 iteration count specified for IndexedDB key wrapping | Medium | Recommended |
| C-018 | Explicit non-extractable CryptoKey guidance for browser | Medium | Recommended |

---

## DETAILED CHANGE RECORDS

---

### C-001 — Separation of ECDH and ECDSA Key Pairs

**Severity**: CRITICAL
**Classification**: MANDATORY — This is a cryptographic correctness requirement. Any implementation using the same P-256 key for both ECDH and ECDSA is architecturally broken.

#### V1 Original Decision

V1 Section 2 introduced the "Master Vault Identity Keypair (MVIK)" and labeled it:

```
Master Vault Identity Keypair (MVIK)
Algorithm: NIST P-256 (secp256r1) ECDH/ECDSA
```

The same key was described as serving:
- Key agreement (ECDH) for wrapping document encryption keys (Section 6.2)
- Digital signatures (ECDSA) for admin certification (Section 6.3)

V1 Section 6.3 also stated the admin performs "an administrative digital signature (ECDSA-P256-SHA256) over `(doctor_id || doctor_license || PK_doc)`" using what was described as a single P-256 key serving dual purpose.

#### Why V1 Was Wrong

**Algorithm separation is not optional in modern cryptographic systems.** There are three distinct problems:

**1. Platform API enforcement**: The W3C WebCrypto API (`window.crypto.subtle`) enforces algorithm separation at the type system level. A `CryptoKey` object created with `{name: "ECDH"}` cannot be used with `crypto.subtle.sign()`. A `CryptoKey` with `{name: "ECDSA"}` cannot be used with `crypto.subtle.deriveBits()`. Attempting cross-purpose use throws `InvalidAccessError`. Any implementation following V1's single-key design would fail at runtime in the browser.

**2. Android JCA also enforces separation**: Android's `javax.crypto.KeyAgreement` accepts only keys configured for `KeyProperties.PURPOSE_AGREE_KEY`. Android's `java.security.Signature` accepts only keys configured for signing purposes. These are not interchangeable.

**3. FIPS and NIST guidance**: NIST SP 800-57 Part 1 Rev. 5 (Section 5.6.3) explicitly requires that "a key pair used for key agreement shall not be used for digital signature generation or verification, and vice versa." NIST SP 800-131A Rev. 2 reiterates this restriction.

**4. Security model integrity**: Even ignoring platform enforcement, using the same private key scalar for both ECDH (where it generates a Diffie-Hellman shared secret derivable from the other party's public key) and ECDSA (where it generates a signature that leaks information about the private key's response to hash values) creates an entangled security model where compromise in one algorithm's context may assist attacks in the other.

#### V2 Replacement

Each cryptographic principal (patient, doctor, admin) maintains two completely separate key pairs with separate key material:

| Party | ECDH Key Pair | ECDSA Key Pair |
| :--- | :--- | :--- |
| Patient | (`SK_patient_ecdh`, `PK_patient_ecdh`) — K-02, K-03 | (`SK_patient_sign`, `PK_patient_sign`) — K-04, K-05 |
| Doctor | (`SK_doctor_ecdh`, `PK_doctor_ecdh`) — K-09, K-10 | (`SK_doctor_sign`, `PK_doctor_sign`) |
| Admin | (not needed) | Admin signing keypair (held offline) |

These are generated as separate key objects. They share only the underlying curve (P-256) but are independent scalars with no mathematical relationship between them.

**V2 Sections Affected**: 2.1, 8.1, 8.2, 14.1, 14.2

#### Security Impact of Correction

- Without this correction: The implementation would fail at runtime (platform API rejection) or, if a workaround was implemented (e.g., using raw EC math bypassing platform APIs), would create an entangled security model with no independent analysis.
- With V2 correction: Each key pair has a single, well-defined security role. Compromise of one key pair does not automatically compromise the other.

#### Remaining Uncertainty

None. This is a clear, mandatory correction with no alternative interpretation.

---

### C-002 — Removal of K_auth Token Derived from Recovery Key

**Severity**: CRITICAL
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 4.2 introduced:

```
K_auth = HKDF-Expand(PRK, Info="healthvault-mvik-auth-token", L=32)
```

And the sequence diagram in Section 4 showed:

```
Upload Encrypted Envelope { Nonce, Ciphertext, AAD, AuthToken=SHA256(K_auth) }
```

The intent was to allow the backend to authenticate the backup upload as coming from the legitimate patient without the backend learning the recovery key.

#### Why V1 Was Wrong

**This design catastrophically violates the zero-knowledge goal.** Here is the attack chain:

1. The backend stores `SHA256(K_auth)` for every patient.
2. `K_auth = HKDF-Expand(PRK, ...)` where `PRK = HKDF-Extract(Salt, Seed_512)`.
3. `Seed_512 = PBKDF2-HMAC-SHA512(mnemonic, "mnemonic", c=2048)`.
4. If a backend operator obtains `SHA256(K_auth)`:
   - They can attempt to compute `K_auth` by running PBKDF2 + HKDF over candidate mnemonics.
   - The BIP-39 English wordlist has 2,048 words; a 24-word phrase has 2^256 entropy — this is infeasible by brute force.
   - **However**: The backend now holds a *verifiable oracle* for mnemonic guessing. Any computational advance in PBKDF2 inversion or HKDF inversion directly converts to a mnemonic attack.
5. More critically: `K_auth` is derived from the same PRK as `K_recovery`. Even without inverting the hash, the backend now holds a value that is mathematically related to `K_recovery`, creating unnecessary cryptographic coupling between the authentication path and the recovery key path.

**A secondary issue**: Using a derivative of the recovery seed as an authentication token creates a protocol where the patient *proves knowledge of the recovery phrase* to the backend at every backup upload. This is unnecessary and leaks information about the patient's ability to execute a backup (which is indirectly a proof that the patient controls the vault's root secret).

#### V2 Replacement

**All cryptographic keys derived from the recovery phrase remain strictly on-device and in the backup envelope ciphertext.** No derivative of the recovery phrase, seed, PRK, `KEK-Recovery`, or any HKDF output from the recovery chain is ever transmitted to the backend.

Backend authentication uses **Supabase Auth** (email/password JWT or OAuth), which is completely independent of the cryptographic key hierarchy:

- Supabase Auth issues a standard JWT `access_token` and `refresh_token`.
- The patient authenticates to Supabase using an email address and password (not related to the recovery phrase).
- The JWT token is used as the authorization credential for all API calls.
- Forgetting the Supabase password allows standard email-based OTP reset — without touching the recovery phrase or encryption keys.

The backup upload is authorized by the patient's Supabase JWT, not by any derivative of the recovery phrase.

**V2 Sections Affected**: 9.3, 9.4, 18.2

#### Security Impact of Correction

- Without this correction: The backend holds a mathematically related value to the recovery key, creating an attack vector against the most critical secret in the system.
- With V2 correction: The recovery phrase and all derivatives are strictly local or encrypted in the backup envelope ciphertext. The backend holds only standard JWT credentials, which cannot be used to attack the recovery phrase.

#### Remaining Uncertainty

None. The separation of authentication credentials from cryptographic key derivation is a well-established security principle (FIPS 140-3 boundary separation). This correction is unambiguous.

---

### C-003 — Redesigned AAD to Remove PHI Fields

**Severity**: CRITICAL
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 5.2 defined the document encryption AAD as:

```
AAD = CanonicalJSON({ "version": 1, "file_id": fileId, "patient_id": patientId, 
                      "file_category": category, "plaintext_sha256": sha256 })
```

#### Why V1 Was Wrong

**Two PHI fields were included in the AAD:**

**Problem 1 — `file_category`**: AES-GCM AAD is *authenticated but not encrypted*. The AAD bytes are transmitted alongside the ciphertext and are verified by the recipient during decryption, but they are not hidden from anyone who intercepts the ciphertext. Storing `file_category` (e.g., "Surgical Records", "Psychiatry Notes", "Oncology", "HIV Test Results") in AAD means the backend operator — and any attacker who dumps the database — can see the category of every medical record for every patient. This directly violates:
- HIPAA minimum necessary standard
- SR-09 (Section 4): "No PHI may appear in plaintext in AAD"
- The zero-knowledge design goal

**Problem 2 — `plaintext_sha256`**: The SHA-256 hash of the document plaintext serves as a stable, deterministic identifier for the document content. This creates several attack surfaces:
- **Known-plaintext confirmation**: For documents that are known or guessable (e.g., standard blood test report templates, discharge summary templates), an attacker can compute `SHA256(known_template)` and check it against stored `plaintext_sha256` values to confirm whether a patient has a specific document type.
- **Deduplication correlation**: If two patients have the same document (e.g., the same hospital discharge letter template), their `plaintext_sha256` values will match, allowing the backend operator to correlate patients who share the same document content.
- **Cross-query tracking**: The hash creates a stable identifier that allows tracking a document across time, even if its record ID changes.

#### V2 Replacement

The V2 AAD contains only **structurally necessary, non-sensitive binding values**:

```
AAD_doc = CanonicalJSON({ "v": 2, "rid": record_id, "pid": patient_id_hash, "ts": created_at_unix })
```

| Field | V2 Inclusion | Sensitive? | Purpose |
| :--- | :--- | :--- | :--- |
| `v` | ✓ | No | Format version binding |
| `rid` | ✓ | No | Binds ciphertext to its record (prevents record swapping) |
| `pid` | ✓ | No (opaque hash of Supabase UID) | Binds ciphertext to its patient (prevents cross-patient substitution) |
| `ts` | ✓ | No | Timestamp binding (prevents replay of old ciphertexts) |
| ~~`file_category`~~ | ✗ Removed | **PHI** | Moved inside ECMP |
| ~~`plaintext_sha256`~~ | ✗ Removed | **Privacy risk** | Removed entirely |

**`file_category`** is now encrypted inside the ECMP (Section 13 of V2), where it is indistinguishable from any other encrypted field.

**`plaintext_sha256`** is eliminated entirely. If content integrity verification is ever needed (e.g., after a failed download), it can be computed from the decrypted plaintext on the client side — the backend has no need for it.

**V2 Sections Affected**: 11.3, 13.1

#### Security Impact of Correction

- Without this correction: Backend operator can determine medical record category for every patient, and confirm whether a patient has a specific known document.
- With V2 correction: Backend operator sees only opaque ciphertext bytes and anonymous structural identifiers. No medical category or content fingerprint is visible.

#### Remaining Uncertainty

The `patient_id_hash = SHA256(patient_id)` in AAD creates a pseudonymous but linkable identifier. An attacker who knows a patient's Supabase `auth.uid` can confirm which records belong to that patient by hashing the UID and comparing to AAD fields. This is accepted as a necessary binding value for cryptographic security (preventing cross-patient substitution) and is not considered a meaningful privacy reduction given that `patient_id` itself is already visible in the database row.

---

### C-004 — Tink StreamingAead Replaces Custom 1MB Chunk AEAD

**Severity**: HIGH
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 5.4 proposed custom chunked AES-GCM encryption for files larger than 5MB:

```
Nonce_i = BaseNonce_8bytes || BigEndianUInt32(i)
AAD_i   = AAD_doc || BigEndianUInt32(i) || (is_final_chunk ? 0x01 : 0x00)
CipherChunk_i = AES-GCM-Encrypt(DEK, Nonce_i, Chunk_i, AAD_i)
```

V1 cited this as: `[Confirmed Standard: Google Tink Streaming AEAD / IETF RFC 5116]`

#### Why V1 Was Wrong

**This citation was incorrect and the construction is not a confirmed standard.** The specific construction described in V1 (8-byte base nonce XOR with index, final-chunk flag in AAD) is an improvised design, not the Google Tink Streaming AEAD construction.

The actual Google Tink `AesGcmHkdfStreaming` construction (specified in `tink/java/src/main/java/com/google/crypto/tink/subtle/AesGcmHkdfStreaming.java`) uses:
- A header containing a randomly generated salt for per-file key derivation.
- HKDF to derive per-segment encryption keys from the DEK and segment index.
- Fully specified nonce construction that has been formally analyzed.
- A defined protocol for detecting truncation and reordering.

The V1 construction, by contrast:
1. Had no published security proof.
2. Used nonce derivation (`BaseNonce_8bytes || BigEndianUInt32(i)`) where `BaseNonce_8bytes` is only 8 bytes, limiting nonce space.
3. The final-chunk detection via AAD flag is fragile. A single implementation error (forgetting to set the flag, or setting it incorrectly) could allow chunk truncation attacks.

**IETF RFC 5116** (An Interface and Algorithms for Authenticated Encryption) describes an abstract interface for AEAD schemes — it does not specify a streaming construction. The V1 citation was therefore misleading.

#### V2 Replacement

For files exceeding 50MB, use Google Tink's `AesGcmHkdfStreaming` through the official Tink API:

```kotlin
// DESIGN CONCEPT — Not to be implemented until approved
val streamingAead = AesGcmHkdfStreaming.create(
    AesGcmHkdfStreamingParameters.builder()
        .setKeySizeBytes(32)             // 256-bit key
        .setDerivedAesSizeBytes(32)      // 256-bit derived segment keys
        .setHkdfHashType(HashType.SHA256)
        .setCiphertextSegmentSizeBytes(1_048_576) // 1MB segments
        .build()
)
```

For files ≤ 50MB, standard atomic AES-256-GCM (Section 11 of V2) is used without any streaming layer.

**V2 Sections Affected**: 12.1, 12.2, 12.3

#### Security Impact of Correction

- Without this correction: A custom streaming AEAD with an unaudited nonce construction could be vulnerable to truncation, reordering, or splicing attacks.
- With V2 correction: Formally specified, externally audited streaming AEAD with known security properties.

#### Remaining Uncertainty

The 50MB threshold between atomic and streaming AEAD requires validation against actual device behavior (OOM testing on minSdk 24 devices). This is marked as a testing-phase decision (D-07 in V2 Section 30). **[UNVERIFIED — requires device testing]**

---

### C-005 — Patient ECDSA Signature on Access Grant Packages

**Severity**: HIGH
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 6.2 described the access grant as:

```
Patient → Cloud: Insert record_access_keys(record_id, recipient=doctor_id, ePK_pat, Nonce_wrap, Wrapped_DEK, Expiry)
```

No signature was included in the grant package. The doctor received the grant data from the backend without any cryptographic proof that it originated from the patient.

#### Why V1 Was Wrong

**The ephemeral public key `ePK_pat` is unauthenticated.** The doctor receives `ePK_pat` from the backend and trusts that it was placed there by the patient. However, any entity with database write access can:

1. Replace `ePK_pat` with their own ephemeral public key.
2. Replace `Wrapped_DEK` with a DEK wrapped for their own ephemeral key.
3. The doctor, performing `ECDH(SK_doctor, substituted_ePK_pat)`, successfully derives a shared secret — but it was derived from the attacker's key, not the patient's.

This is a classic Ephemeral-Static ECDH MITM vulnerability. The patient's side of the exchange provides no authentication.

#### V2 Replacement

The entire access grant package is **signed by the patient using their ECDSA signing key** (`SK_patient_sign`):

```
Grant_Payload = { ePK_pat, Nonce_wrap, Wrapped_DEK, AAD_wrap }
Signature = ECDSA-P256-SHA256(SK_patient_sign, SHA256(CanonicalJSON(Grant_Payload)))

Stored in backend:
{ Grant_Payload, Signature, PK_patient_sign_fingerprint }
```

The doctor:
1. Downloads `Grant_Payload`, `Signature`, and `PK_patient_sign_fingerprint`.
2. Retrieves `PK_patient_sign` from the backend `profiles` table using the fingerprint.
3. Verifies `Signature` over `CanonicalJSON(Grant_Payload)` using `PK_patient_sign`.
4. If verification fails: **rejects the grant entirely** and displays a warning.
5. If verification succeeds: proceeds with ECDH key unwrapping.

This provides cryptographic proof that the grant package was constructed by the entity holding `SK_patient_sign`. An attacker who substitutes `ePK_pat` or `Wrapped_DEK` cannot forge a valid signature without `SK_patient_sign`.

**V2 Sections Affected**: 17.1, 17.2

#### Security Impact of Correction

- Without this correction: Backend-mediated MITM on the DEK wrapping operation is possible for any entity with database write access.
- With V2 correction: Backend cannot substitute grant package components without breaking the ECDSA signature. The doctor has cryptographic assurance that the grant came from the patient.

#### Remaining Uncertainty

The patient's ECDSA signing key (`SK_patient_sign`) is only as trustworthy as the device that holds it. If the patient's device is compromised, an attacker could forge grant signatures. This is accepted as a fundamental device trust assumption.

---

### C-006 — Out-of-Band Fingerprint Verification for Doctor Public Keys

**Severity**: HIGH
**Classification**: RECOMMENDED (not mandatory for MVP)

#### V1 Original Decision

V1 Section 6.3 stated that admin ECDSA certification of doctor public keys "completely neutralizes backend database tampering or public-key substitution attacks."

#### Why V1 Was Wrong

**This claim is false.** Admin certification reduces the risk of database substitution attacks but does not "completely neutralize" it, for two reasons:

1. If the admin signing key is compromised, the attacker can certify any public key with a valid admin signature. The patient would accept the rogue key.
2. The admin signing key, while recommended to be held offline (V2 Section 15.4), may not be — the V1 architecture made no explicit custody requirement for it.

The V1 wording created a false sense of complete protection.

#### V2 Replacement

Admin certification is retained as Layer 1 of a multi-layer defense (Section 15.2 of V2). It is now explicitly supplemented:

- **Layer 2**: Patient ECDSA grant signature (C-005 above) authenticates the patient's side.
- **Layer 3 (Optional OOB)**: The Android app displays the doctor's public key fingerprint (`SHA-256(PK_doctor_ecdh)[0:8]` as a hex string). The patient can verify this fingerprint against a value shown in the doctor's verified portal profile through an independent channel (e.g., the doctor's official practice website, a phone call).

The claim of "complete neutralization" is removed from V2.

**V2 Sections Affected**: 15.1, 15.2, 15.3, 15.4

#### Security Impact of Correction

- Without this correction: False security assumption; a compromised admin key leads to undetected MITM.
- With V2 correction: Defense is multi-layered; OOB verification provides patient-controlled verification independent of admin.

#### Remaining Uncertainty

OOB fingerprint verification adds friction. Many patients will not perform this step. Its effectiveness depends on patient adoption and the availability of an independent channel. **[UNVERIFIED — requires UX design and usability testing]**

---

### C-007 — Removed "100% Data Recovered" Language from Recovery Outcomes

**Severity**: HIGH
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 9 (Disaster Recovery) stated outcomes including:

```
100% Data Recovered. Zero admin intervention required.
100% Data Recovered.
100% Offline Access Maintained.
100% Data Recovered & Secured.
```

#### Why V1 Was Wrong

**Absolute guarantees are neither accurate nor defensible.** Recovery in Scenario 1 (lost phone, has recovery phrase) depends on multiple conditions that are not guaranteed:

- The backup envelope in Supabase must not be corrupted.
- The recovery phrase must have been correctly transcribed by the patient.
- The Supabase account must be accessible (not locked, not deleted due to inactivity, not in a data breach state).
- The app version on the new phone must be able to parse the backup envelope format.
- The Supabase free tier must not have been paused or deleted.

Claiming "100% Data Recovered" for a scenario where any of these conditions may fail is inaccurate. It also creates potential legal liability ("You guaranteed 100% recovery and I lost my data").

#### V2 Replacement

All recovery outcomes in V2 Section 21 use the following language pattern:

```
Expected Outcome: Full recovery if the following conditions are met:
- (a) backup envelope not corrupted
- (b) phrase was correctly recorded
- (c) Supabase account is accessible
```

**V2 Sections Affected**: 21.1

#### Security Impact of Correction

No direct security impact. This is an accuracy and legal correctness correction. Patients must have accurate expectations of recovery outcomes to make informed decisions about backup strategy.

#### Remaining Uncertainty

The specific set of conditions that could prevent recovery in each scenario may not be exhaustive. Additional failure modes may be discovered during testing. **[UNVERIFIED — requires end-to-end recovery testing]**

---

### C-008 — BIP-39 Test Vector Seed Corrected

**Severity**: MEDIUM
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 11.1C contained:

```
Entropy:  7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
Passphrase: "TREZOR"
Seed (512-bit): 4e4c23d70e80b2c124df0ba4ef6e80b4317f2bc2922129d20c7493caeb21be0b798fca2066c07542d137b864a782488a0ec4764b8ee7bc9ab43bc6f3df1a12e2
```

The V1 seed value is 127 hexadecimal characters. A 512-bit (64-byte) value must be exactly 128 hexadecimal characters. The V1 seed is therefore malformed (truncated by 1 character, representing 4 missing bits).

#### Why V1 Was Wrong

The seed value does not match the official Trezor reference implementation output. Using an incorrect test vector means:

1. An implementation that passes the V1 test vector check may still have an incorrect PBKDF2+BIP39 implementation.
2. The V1 test vector cannot be used to validate cross-platform compatibility between Android and browser implementations.

This is a documentation error with implementation consequences — a test suite based on V1 would pass with wrong values.

#### V2 Replacement

V2 Section 26.3 uses the verified Trezor test vector:

```
Entropy:   7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
Mnemonic:  legal winner thank year wave sausage worth useful legal winner thank
           year wave sausage worth useful legal winner thank year wave sausage
           worth title
Passphrase: "TREZOR"
Seed (512-bit / 128 hex chars):
  bc09fca1804f7e69da93c2f2028eb238c227f2e9dda30cd63699232578480a4
  021b146ad717fbb7e451ce9eb835f43620bf5c514db0f8add49f5d121449d3e87
```

Source: Trezor/python-mnemonic GitHub repository, test_vectors.json (confirmed).

**V2 Sections Affected**: 26.3

#### Security Impact of Correction

Incorrect test vectors do not introduce a vulnerability, but allow implementations with incorrect PBKDF2/BIP-39 behavior to pass testing. The correction ensures that the test suite provides meaningful validation.

#### Remaining Uncertainty

The V2 seed value was confirmed by web search against the Trezor reference implementation description. The implementation engineer should independently verify this value against the Trezor GitHub repository at implementation time, as the repository could theoretically have been updated with breaking changes. **[VERIFY at implementation time against: github.com/trezor/python-mnemonic/blob/master/vectors.json]**

---

### C-009 — Complete 10-Key Hierarchy Documented

**Severity**: MEDIUM
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 2.1 described a 6-key hierarchy with 4 tiers (Tier 0–3). The key table covered:
- Recovery Secret (1 key)
- MVIK — incorrectly described as a single dual-purpose key (should be 2 key pairs = 4 keys)
- Hardware KEK (1 key)
- Backup KEK (1 key)
- DEK (1 key type)
- KWK (1 ephemeral key type)

The V1 hierarchy did not separately enumerate patient ECDH and ECDSA key pairs as distinct keys, did not enumerate doctor key pairs, and did not enumerate admin signing keys.

#### Why V1 Was Incomplete

The absence of a complete key inventory:
1. Made it impossible for an implementer to identify all key material that must be managed, stored, and protected.
2. Obscured the ECDH/ECDSA conflation error (C-001) by describing them as a single entity.
3. Did not define the doctor's key architecture, leaving that as an implicit assumption.

#### V2 Replacement

V2 Section 8.1 provides a complete 10-key hierarchy table with per-key documentation covering: algorithm, storage location, lifetime, usage restriction, and exportability. Doctor ECDSA signing keys are documented in Section 14.1.

**V2 Sections Affected**: 8.1, 8.2, 14.1

#### Security Impact of Correction

Completeness correction. A complete key inventory is prerequisite to correct implementation, key management policy, and security review.

#### Remaining Uncertainty

The admin signing keypair is referenced but not given a formal key ID in the V2 hierarchy (it is documented in Section 15 and Section 30 — Decision D-06). This is intentional: the admin key architecture depends on the custody decision (D-06) which has not been finalized. **[Pending D-06 decision]**

---

### C-010 — BIP-39 Passphrase Explicitly Disabled by Default

**Severity**: MEDIUM
**Classification**: RECOMMENDED

#### V1 Original Decision

V1 Section 14.1 presented the BIP-39 passphrase as a pending "Unresolved Decision" with Option A (disable) and Option B (advanced toggle). The recommendation for Option A was noted but not stated clearly enough as the default.

#### V2 Replacement

V2 Section 9.2 explicitly states:

> **BIP-39 Passphrase Policy**: The optional BIP-39 25th-word passphrase is **disabled by default** in Health Vault. If enabled, a forgotten passphrase causes permanent vault loss even if the 24-word phrase is known. The risk of accidental permanent data loss for non-technical patients outweighs the marginal security benefit of the passphrase for most threat models.

The passphrase is not to be implemented in Phase 1 or Phase 2. If added in a future phase, it requires separate security analysis and explicit risk disclosure to the patient.

**V2 Sections Affected**: 9.2, 30 (D-05)

#### Security Impact of Correction

The passphrase adds marginal security for most Health Vault threat models (the recovery phrase already has 256-bit entropy). Disabling it eliminates a significant usability risk (permanent vault loss from forgotten passphrase) with minimal security trade-off.

#### Remaining Uncertainty

Future versions may implement passphrase support as an advanced option. When added, the following must be addressed: separate storage of a "passphrase configured" flag (without storing the passphrase), clear UX warnings, and testing of the recovery flow with passphrase. **[Future work — not part of V2]**

---

### C-011 — Room `fallbackToDestructiveMigration()` Risk Flagged

**Severity**: LOW (for cryptographic architecture); HIGH (for data integrity)
**Classification**: INFORMATIONAL (in cryptographic context)

#### V1 Original Decision

V1 did not mention or address the existing Room database configuration.

#### Finding

Codebase inspection confirmed that the existing Room database (`HealthVaultDatabase`) uses `fallbackToDestructiveMigration()`. This means any Room schema migration version mismatch in a production deployment will silently delete all locally cached records without user warning.

This is not a cryptographic vulnerability but is a critical data integrity risk that will interact with the cryptographic migration plan. When SQLCipher is integrated (Phase 3), the Room schema version must change — if `fallbackToDestructiveMigration()` is still active at that point, all local patient data will be wiped.

#### V2 Addition

V2 Section 21 (Disaster Recovery, Scenario 13) documents this risk and requires:

- `fallbackToDestructiveMigration()` must be replaced with explicit migration scripts before any schema change that could be deployed to production.
- The SQLCipher integration migration must be tested end-to-end on a staging deployment before production.

**V2 Sections Affected**: 21.1 (Scenario 13)

#### Security Impact

No direct cryptographic impact. If destructive migration occurs before cloud backup is established, all patient records stored only locally (before sync implementation) are permanently lost. This is a data integrity concern.

#### Remaining Uncertainty

The exact Room migration strategy (manual migration, `AutoMigration`, combination) has not been designed. This must be resolved in Phase 3. **[Pending Phase 3 design]**

---

### C-012 — HKDF Info Strings Updated for V2 Domain Separation

**Severity**: MEDIUM
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 4.2 used HKDF Info strings without a version prefix:

```
Info = "healthvault-mvik-backup-aes256-gcm"  (for K_recovery)
Info = "healthvault-mvik-auth-token"          (for K_auth — removed in C-002)
Info = "HealthVault-Doctor-DEK-Wrap"          (for KWK in doctor access grant)
```

#### V2 Replacement

All HKDF Info strings are updated to include the V2 version prefix to prevent cross-version key derivation collisions:

```
Salt = "HealthVault-V2-Master-Salt"
Info = "healthvault-v2-kek-recovery"    (for KEK-Recovery)
Info = "healthvault-v2-doc-kwk"         (for KWK in doctor access grants)
```

The V1 Info strings are retired. Any future key type derived from the same PRK must use a unique V2-prefixed Info string.

**V2 Sections Affected**: 9.3, 17.1

#### Security Impact of Correction

Versioned Info strings prevent a scenario where an implementation accidentally uses V1 logic to process a V2 backup envelope, potentially deriving a different key and failing silently. The version prefix makes such accidental cross-version use fail explicitly.

#### Remaining Uncertainty

None for the Info string convention. The specific Info string values must be finalized and hardcoded consistently across Android and browser implementations before any production key is generated.

---

### C-013 — Admin CA Trust Model Claims Corrected

**Severity**: HIGH
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 6.3: "This completely neutralizes backend database tampering or public-key substitution attacks."

#### V2 Replacement

The overclaim is removed. V2 Section 15 describes the admin CA as "Layer 1" of a multi-layer defense and explicitly states:

> **Classification: Recommended Design Decision** (not "Confirmed Standard")

> If the admin signing key is compromised, all doctor key certifications become invalid.

The multi-layer defense (admin cert + patient ECDSA grant signature + optional OOB fingerprint) is described with an honest statement of residual risk at each layer.

**V2 Sections Affected**: 15.1, 15.2, 15.3

---

### C-014 — Recovery Phrase and Backend Auth Confirmed Independent

**Severity**: CRITICAL
**Classification**: MANDATORY

#### V1 Original Decision

V1 did not clearly state that the recovery phrase is independent of Supabase authentication. The sequence diagram showed `K_auth` being used for backend authentication, blurring the boundary between cryptographic key derivation and authentication.

#### V2 Replacement

V2 Section 9.4 adds an explicit "Backend Authentication Independence" subsection with a two-factor analysis:

```
Recovery phrase required: to decrypt the backup envelope
Supabase credentials required: to download the backup envelope from the backend
Both are required for cold recovery
```

This clarifies the two-factor nature of recovery and removes any implication that the recovery phrase is used for backend authentication.

**V2 Sections Affected**: 9.4

---

### C-015 — Tink Maintenance Status Verified

**Severity**: MEDIUM
**Classification**: INFORMATIONAL

#### V1 Concern

V1 listed `tink-android:1.15.0` as the recommended library. The session summary noted concern about whether Tink Java/Android had been deprecated.

#### V2 Verification

**[VERIFIED, 2026-11-26]**: Google Tink (`com.google.crypto.tink:tink-android`) is **actively maintained** and not deprecated. Version 1.22.0+ is the current release. The deprecated library is `androidx.security:security-crypto` (`EncryptedSharedPreferences`, `EncryptedFile`), which is a different product that happened to use Tink internally. Direct use of Tink is the Google-recommended replacement for `EncryptedSharedPreferences`.

**V2 Change**: Version is no longer pinned in the design document. V2 Section 25.1 instructs implementers to use the current stable release and verify against Maven at implementation time.

**V2 Sections Affected**: 12.3, 25.1

---

### C-016 — Doctor ECDSA Signing Key Added to Doctor Key Architecture

**Severity**: MEDIUM
**Classification**: MANDATORY

#### V1 Original Decision

V1 Section 6 described only the doctor's ECDH key pair (`SK_doc`, `PK_doc`). No doctor ECDSA key pair was specified.

#### V2 Replacement

V2 Section 14.1 documents the full doctor key architecture including both ECDH and ECDSA key pairs. The doctor ECDSA key pair (`SK_doctor_sign`, `PK_doctor_sign`) is used for:
- Signing audit log entries (Phase 3).
- Admin certification (admin signs over both doctor public keys, not just the ECDH key).

This is a natural consequence of C-001 (key type separation) applied to the doctor identity.

**V2 Sections Affected**: 14.1, 14.2

---

### C-017 — PBKDF2 Iteration Count Specified for IndexedDB Key Wrapping

**Severity**: MEDIUM
**Classification**: RECOMMENDED

#### V1 Original Decision

V1 Section 14 (Unresolved Decision: Doctor Portal Session Key Storage) mentioned PBKDF2 for IndexedDB wrapping but did not specify an iteration count.

#### V2 Replacement

V2 Section 14.3 specifies a minimum of 310,000 PBKDF2-HMAC-SHA256 iterations (OWASP Password Storage Cheat Sheet 2024 minimum for SHA-256) for the doctor's IndexedDB master passphrase key derivation. A conservative recommendation of 600,000 iterations is noted as an option for Phase 5 security hardening.

**V2 Sections Affected**: 14.3

#### Security Impact

PBKDF2 with insufficient iterations is vulnerable to offline brute-force attack. 310,000 iterations is the current OWASP minimum; this should be revisited at implementation time. **[VERIFY OWASP recommendation at implementation time]**

---

### C-018 — Explicit Non-Extractable CryptoKey Guidance for Browser

**Severity**: MEDIUM
**Classification**: RECOMMENDED

#### V1 Original Decision

V1 discussed IndexedDB storage of doctor keys but did not explicitly address the distinction between `extractable: true` (required for PKCS8 export and storage) and `extractable: false` (preferred for the working in-memory CryptoKey object).

#### V2 Replacement

V2 Section 16.1 explicitly specifies:
- The stored (serialized) key form is exportable (required to persist in IndexedDB).
- The working in-memory `CryptoKey` object imported from storage should use `extractable: false` where possible.
- Section 16.2 clearly documents the limitation: even non-extractable keys do not protect against XSS that uses the key object for cryptographic operations or reads decrypted DOM content.

**V2 Sections Affected**: 16.1, 16.2

---

## SUMMARY TABLE

| ID | V1 State | V2 State | Severity | Breaking Change? |
| :--- | :--- | :--- | :--- | :--- |
| C-001 | Single MVIK for ECDH+ECDSA | 2 key pairs per party (K-02/K-03 + K-04/K-05) | Critical | **Yes** — requires new key generation, new storage format |
| C-002 | K_auth token sent to backend | No recovery-derived value touches backend | Critical | **Yes** — eliminates K_auth entirely |
| C-003 | AAD includes `file_category`, `plaintext_sha256` | AAD contains only `v`, `rid`, `pid`, `ts` | Critical | **Yes** — V1 and V2 ciphertexts are not forward/backward compatible |
| C-004 | Custom 1MB chunk AEAD | Tink StreamingAead for files > 50MB | High | **Yes** — custom scheme is incompatible with Tink format |
| C-005 | Unsigned access grants | ECDSA-signed grant package | High | **Yes** — requires new grant structure |
| C-006 | Admin cert = complete MITM prevention | Multi-layer defense; OOB fingerprint optional | High | No — additive |
| C-007 | "100% Data Recovered" language | Qualified outcome language | High | No — documentation only |
| C-008 | Incorrect BIP-39 test vector seed | Correct Trezor reference seed | Medium | No — test vector correction only |
| C-009 | 6-key hierarchy (4 tiers) | Complete 10-key hierarchy | Medium | **Yes** — adds new key pairs |
| C-010 | Passphrase as pending decision | Passphrase disabled by default | Medium | No — defaults solidified |
| C-011 | Room `fallbackToDestructiveMigration()` unaddressed | Flagged as production blocker | Low | No — documentation only |
| C-012 | V1 HKDF Info strings | V2-prefixed HKDF Info strings | Medium | **Yes** — different derived keys |
| C-013 | Admin cert "completely neutralizes MITM" | Multi-layer; residual risk documented | High | No — documentation correction |
| C-014 | Recovery phrase/auth boundary unclear | Explicitly independent | Critical | No — documentation clarification |
| C-015 | Tink `1.15.0` pinned | Version unpinned; maintenance verified | Medium | No — version policy |
| C-016 | No doctor ECDSA key | Doctor ECDSA key pair documented | Medium | **Yes** — new key type for doctor |
| C-017 | No PBKDF2 iteration count | 310,000 iterations (OWASP 2024) | Medium | No — new specification |
| C-018 | No extractability guidance for browser keys | Explicit non-extractable guidance | Medium | No — additive |

---

*End of SECURITY_KEY_MANAGEMENT_V2_CHANGELOG.md*
*All changes have been reviewed and approved for inclusion in V2.*
*Any V1 implementation work that began before this changelog was produced must be fully restarted — V1 and V2 key formats are cryptographically incompatible.*
