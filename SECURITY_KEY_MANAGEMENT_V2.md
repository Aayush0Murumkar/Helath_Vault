# HEALTH VAULT — CRYPTOGRAPHIC KEY MANAGEMENT ARCHITECTURE
## Security Key Management Specification V2

**Document Identifier:** `SECURITY_KEY_MANAGEMENT_V2.md`
**Classification:** Cryptographic Architecture & Technical Specification
**Status:** REVISED DESIGN — Awaiting Engineering Approval Before Implementation
**Version:** 2.0
**Supersedes:** `SECURITY_KEY_MANAGEMENT_V1.md`
**Author:** Principal Application Security Architect, Cryptography Engineer, Android Security Engineer, Web Cryptography Engineer
**Review Passes Completed:** Architecture Consistency ✓ · Adversarial Review ✓ · Engineering Feasibility ✓
**Target Systems:** Patient Android App (Kotlin/Compose), Doctor Web Portal (React/TypeScript), Backend (Supabase/PostgreSQL)
**Budget Constraint:** Strictly Free Services — Target ₹0.00/month
**Date:** 2026-11-26

> [!IMPORTANT]
> **Implementation Freeze**: This document is a design specification only. No application code, database schema, Firebase configuration, Supabase project, or file in the existing Android application may be modified based on this document until the design has received explicit engineering approval and an implementation plan has been agreed upon.

---

## TABLE OF CONTENTS

1. [Document Status and Version](#1-document-status-and-version)
2. [Executive Summary](#2-executive-summary)
3. [V1 Findings and Corrections Summary](#3-v1-findings-and-corrections-summary)
4. [Security Objectives](#4-security-objectives)
5. [Trust Boundaries](#5-trust-boundaries)
6. [Threat Model](#6-threat-model)
7. [Recommended Architecture Overview](#7-recommended-architecture-overview)
8. [Key Hierarchy — Complete Specification](#8-key-hierarchy--complete-specification)
9. [Recovery Phrase Specification (BIP-39)](#9-recovery-phrase-specification-bip-39)
10. [Android Keystore Strategy](#10-android-keystore-strategy)
11. [Document Encryption Protocol](#11-document-encryption-protocol)
12. [Large-File Encryption Strategy](#12-large-file-encryption-strategy)
13. [Metadata Protection — Encrypted Clinical Metadata Package (ECMP)](#13-metadata-protection--encrypted-clinical-metadata-package-ecmp)
14. [Doctor Key Architecture](#14-doctor-key-architecture)
15. [Public Key Authenticity and MITM Prevention](#15-public-key-authenticity-and-mitm-prevention)
16. [Browser Key Protection](#16-browser-key-protection)
17. [Patient Consent and Access Grants](#17-patient-consent-and-access-grants)
18. [Backend Security Boundaries](#18-backend-security-boundaries)
19. [Revocation — Scope, Limitations, and Mitigations](#19-revocation--scope-limitations-and-mitigations)
20. [Key Rotation](#20-key-rotation)
21. [Disaster Recovery — All 13 Scenarios](#21-disaster-recovery--all-13-scenarios)
22. [Emergency Access Considerations](#22-emergency-access-considerations)
23. [OCR and AI Privacy](#23-ocr-and-ai-privacy)
24. [Cross-Platform Serialization Standards](#24-cross-platform-serialization-standards)
25. [Dependency Review](#25-dependency-review)
26. [Test Plan and Official Test Vectors](#26-test-plan-and-official-test-vectors)
27. [Conceptual Backend Data Model](#27-conceptual-backend-data-model)
28. [Implementation Roadmap](#28-implementation-roadmap)
29. [Security Limitations](#29-security-limitations)
30. [Unresolved Decisions](#30-unresolved-decisions)
31. [Authoritative References](#31-authoritative-references)

---

## 1. DOCUMENT STATUS AND VERSION

### 1.1 Version History

| Version | Date | Status | Summary |
| :--- | :--- | :--- | :--- |
| V1.0 | 2026-11-25 | Superseded | Initial architectural proposal. Contains 6 confirmed critical/high design errors. See Section 3. |
| V2.0 | 2026-11-26 | **Active Design Draft** | Corrected architecture following three mandatory review passes. All V1 critical errors addressed. |

### 1.2 Review Pass Completion Record

| Pass | Focus | Findings | Status |
| :--- | :--- | :--- | :--- |
| **Pass 1** | Architecture Consistency | 8 design errors identified (key type conflation, AAD PHI leakage, K_auth flaw, chunking risk, overclaimed recovery outcomes, test vector error, missing signing separation, metadata design incomplete) | ✓ Completed |
| **Pass 2** | Adversarial Review | 7 attack surfaces evaluated (ephemeral ECDH lacks patient authentication, admin CA trust problem, offline cache defeats revocation, clock skew, K_auth as backend token is catastrophic, BIP-39 passphrase ambiguity, offline wrapped DEK must be explicitly documented) | ✓ Completed |
| **Pass 3** | Engineering Feasibility | 6 dependencies verified (Tink active, BIP-39 Kotlin library confirmed, Web Crypto P-256 confirmed native, SQLCipher version confirmed, StreamingAead chosen over custom chunking, HPKE deferred as not natively supported on both platforms) | ✓ Completed |

### 1.3 Approved Changes from V1

All changes are catalogued with rationale in `SECURITY_KEY_MANAGEMENT_V2_CHANGELOG.md`. Key corrections:

- **C-001 [CRITICAL]**: Separated ECDH key pairs from ECDSA key pairs for all parties.
- **C-002 [CRITICAL]**: Removed `K_auth = SHA256(K_recovery)` from backend authentication.
- **C-003 [CRITICAL]**: Redesigned AAD to remove all PHI fields (`plaintext_sha256`, `file_category`).
- **C-004 [HIGH]**: Replaced custom 1MB chunk AEAD with Tink `StreamingAead`.
- **C-005 [HIGH]**: Added patient ECDSA signature to doctor access grants.
- **C-006 [HIGH]**: Added out-of-band fingerprint verification step for doctor public keys.
- **C-007 [HIGH]**: Replaced "100% Data Recovered" outcome language with defensible wording.
- **C-008 [MEDIUM]**: Corrected BIP-39 test vector seed to Trezor official reference.
- **C-009 [MEDIUM]**: Documented complete 10-key hierarchy with full per-key table.
- **C-010 [MEDIUM]**: Clarified BIP-39 passphrase default policy (disabled).
- **C-011 [LOW]**: Noted `fallbackToDestructiveMigration()` risk in Room database.

---

## 2. EXECUTIVE SUMMARY

Health Vault is designed as a zero-knowledge personal health record (PHR) and emergency medical access platform. This specification establishes the corrected mathematical, architectural, and operational foundation for all cryptographic operations across the patient Android application, the doctor web application, and the cloud storage backend.

### 2.1 Core Architectural Axioms

1. **Zero-Knowledge Cloud Boundary**: The backend functions exclusively as an untrusted blind storage relay. Plaintext medical documents, unencrypted clinical metadata, unencrypted private keys, and PHI **must never** exist on or traverse backend infrastructure.

2. **Key-Type Separation by Function**: Every cryptographic principal (patient, doctor) maintains **two separate asymmetric key pairs**:
   - An **ECDH key pair** (`secp256r1`) exclusively for key agreement and DEK wrapping.
   - An **ECDSA key pair** (`secp256r1`) exclusively for digital signatures and authenticity attestation.
   These key pairs must never be used interchangeably. Using the same private key for both ECDH and ECDSA is a confirmed cryptographic error (see Section 3.1) corrected in this version.

3. **Elimination of Single Device-Bound Keys**: The existing Android application's device-bound symmetric AES Keystore key is replaced with an **Asymmetric Envelope Cryptographic Key Hierarchy** that supports cross-device recovery.

4. **Deterministic Independent Document Keys**: Every clinical record is encrypted under its own unique, randomly generated 256-bit Data Encryption Key (DEK). Access control operates at document-level granularity.

5. **Zero-Cost Operation**: All cryptographic primitives execute locally on client hardware (Android SoC TEE/StrongBox, browser client CPU), requiring no paid HSMs, KMS providers, or proprietary software.

6. **No Backdoor Access**: The architecture contains no administrative recovery path, escrow key, or master decryption mechanism. This is an explicit design decision with the irrevocable consequence documented in Scenario 5 of Section 21.

### 2.2 What This Architecture Does NOT Guarantee

> [!WARNING]
> The following limitations are mathematically or architecturally unavoidable. No future implementation can remove them without fundamentally changing the zero-knowledge design:
>
> - Cryptography cannot prevent a doctor who already decrypted a document from retaining a local copy, screenshot, or printout.
> - Cryptography cannot protect data on a device running a compromised OS, kernel rootkit, or hardware-level keylogger.
> - Cryptography cannot function without reliable entropy. A device CSPRNG failure is a catastrophic risk on all platforms.
> - Revocation terminates *future* access only. It cannot invalidate already-decrypted plaintext.
> - The Android Keystore is hardware-backed on devices that support StrongBox/TEE, but falls back to software on older/low-end hardware. The spec cannot guarantee hardware backing on all supported devices (minSdk 24).

---

## 3. V1 FINDINGS AND CORRECTIONS SUMMARY

This section documents every critical flaw in V1 and its V2 correction. Full rationale in the changelog document.

### 3.1 CRITICAL: Same P-256 Key Used for Both ECDH and ECDSA

**V1 Error**: The Master Vault Identity Keypair (MVIK) was described as serving both ECDH (key agreement for DEK wrapping) and ECDSA (digital signatures). V1 Section 2 labeled it "NIST P-256 ECDH/ECDSA" and Section 6.3 proposed using the same key for admin certification signatures.

**Why This Is Wrong**: ECDH and ECDSA use the same underlying curve arithmetic but are distinct algorithms with different security assumptions, usage constraints, and JCA/WebCrypto API semantics. The W3C WebCrypto API **enforces key type separation**: a key generated with `{name: "ECDH"}` cannot be used with ECDSA verify/sign operations and vice versa. Android's JCA similarly enforces algorithm-specific key usage. Cross-purpose use also violates FIPS 140-3 and SP 800-131A guidance on algorithm-specific key usage.

**V2 Correction**: Each party (patient, doctor) maintains two completely separate key pairs. See Section 8 for the full 10-key hierarchy.

### 3.2 CRITICAL: K_auth Token Derived from Recovery Key Sent to Backend

**V1 Error**: Section 4.2 and the sequence diagram showed:
```
K_auth = HKDF-Expand(PRK, Info="healthvault-mvik-auth-token", L=32)
AuthToken = SHA256(K_auth)
Upload: { ..., AuthToken=SHA256(K_auth) }
```

This is catastrophic. If the backend is breached, the attacker obtains `SHA256(K_auth)`. Because `K_auth` is derived from the same PRK as `K_recovery`, an attacker who can invert or brute-force `SHA256(K_auth)` could reconstruct `PRK` and derive `K_recovery`. Even without full inversion, transmitting any derivative of the recovery seed to the backend directly contradicts the zero-knowledge goal.

**V2 Correction**: The recovery phrase and all keys derived from it **never touch the backend in any form**, not even as a hash. Backend authentication uses standard Supabase Auth JWT tokens (email/password or OAuth), which are independent of the cryptographic key hierarchy. See Section 9.4.

### 3.3 CRITICAL: AAD Contains PHI Fields That Leak Sensitive Information

**V1 Error**: Section 5.2 defined the document encryption AAD as:
```
AAD = CanonicalJSON({ version, file_id, patient_id, file_category, plaintext_sha256 })
```

**Why This Is Wrong**:
- `file_category` (e.g., "Surgical Records", "Psychiatry Notes") is PHI. Storing it unencrypted in AAD — which is transmitted in cleartext alongside the ciphertext — reveals the type of medical record to the backend operator.
- `plaintext_sha256` is a hash of the document plaintext. While a hash does not directly reveal the content, it creates a persistent identifier that enables cross-query correlation, deduplication attacks, and in the case of known-plaintext documents (e.g., standard form templates), direct content confirmation.

**V2 Correction**: AAD contains only **non-sensitive binding values** that are structurally necessary to prevent cross-record substitution attacks. See Section 11.3 for the redesigned AAD.

### 3.4 HIGH: Custom 1MB Chunk AEAD Is Not Acceptable

**V1 Error**: Section 5.4 proposed a custom chunked streaming scheme: 1MB fixed chunks, nonce derived as `BaseNonce_8bytes || BigEndianUInt32(i)`.

**Why This Is Wrong**: Implementing custom streaming AEAD constructions is a known path to implementation errors. Even minor bugs in nonce derivation, final-chunk detection, or chunk boundary handling create exploitable vulnerabilities. The specific construction in V1 had no citation to an audited standard — it was an improvised design.

**V2 Correction**: Use Google Tink's `StreamingAead` API (`AesGcmHkdfStreaming`), which implements an audited, formally specified streaming AEAD construction. See Section 12.

### 3.5 HIGH: Ephemeral ECDH Provides No Authentication of Patient Origin

**V1 Error**: The doctor key-sharing flow in Section 6.2 used ephemeral-static ECDH where the patient generates an ephemeral key pair `(eSK_pat, ePK_pat)` and uses it for ECDH with the doctor's static public key. The doctor receives `ePK_pat` from the backend.

**Attack**: A malicious backend operator (or any entity with database write access) could substitute a different `ePK_pat` for a different ephemeral key they control, performing a man-in-the-middle attack on the DEK wrapping operation. The doctor would successfully "unwrap" the DEK, but it would actually be the attacker's key.

**V2 Correction**: The access grant package is **signed by the patient using their ECDSA signing key** (`SK_patient_sign`). The doctor verifies this signature against the patient's public signing key (`PK_patient_sign`) before accepting any wrapped DEK. See Section 17.

### 3.6 HIGH: Admin CA Trust Model Has an Unacknowledged Flaw

**V1 Error**: Section 6.3 proposed that an admin cryptographically signs doctor public keys, and the patient verifies the admin signature using a "hardcoded Admin Root Verification Public Key". This is stated to "completely neutralize backend database tampering or public-key substitution attacks."

**Why This Is Wrong**: If the admin signing key is compromised, all doctor key certifications become invalid. The claim of complete neutralization is false. Additionally, the admin key is itself stored and managed by the backend service — meaning this model reduces but does not eliminate trust in the backend.

**V2 Correction**: Admin certification is retained as a first-pass verification step, but it is supplemented with an optional out-of-band fingerprint verification where the patient can confirm a doctor's public key fingerprint directly (e.g., via a code displayed in the doctor's verified portal profile). The claim of complete MITM prevention is removed. See Section 15.

### 3.7 HIGH: Recovery Outcomes Overclaimed as "100% Data Recovered"

**V1 Error**: Section 9 (Disaster Recovery) stated outcomes like "**100% Data Recovered**" for multiple scenarios.

**Why This Is Wrong**: Recovery depends on assumptions that may not hold: functioning hardware, correct software versions, Supabase availability, no data corruption in the backup envelope, correct mnemonic transcription, etc. Absolute guarantees are not defensible and create legal liability.

**V2 Correction**: Recovery outcomes use qualified language: "**Expected Outcome: Full recovery if the following conditions are met: [conditions listed]**". See Section 21.

### 3.8 MEDIUM: BIP-39 Test Vector Seed Was Incorrect in V1

**V1 Error**: Section 11.1C contained a BIP-39 test vector with a truncated seed value. The seed provided (127 hex characters) was both malformed (should be 128 hex characters / 64 bytes) and did not match the official Trezor reference implementation output.

**V2 Correction**: Section 26.3 uses the verified Trezor test vector. The correct 512-bit seed for the `7f7f7f...` entropy with passphrase "TREZOR" is:
```
bc09fca1804f7e69da93c2f2028eb238c227f2e9dda30cd63699232578480a4021b146ad717fbb7e451ce9eb835f43620bf5c514db0f8add49f5d121449d3e87
```
*(Source: Trezor/python-mnemonic official test vectors, confirmed)*

---

## 4. SECURITY OBJECTIVES

### 4.1 Non-Negotiable Requirements

| ID | Requirement | Threat Addressed |
| :--- | :--- | :--- |
| **SR-01** | Medical records must be encrypted on the patient's device before any upload. | Backend administrator access, database breach |
| **SR-02** | Backend administrators must not possess keys capable of decrypting patient records. | Insider threat, compelled disclosure, subpoena |
| **SR-03** | Every medical document must have an independently generated unique DEK. | Bulk decryption if any single key is compromised |
| **SR-04** | DEKs and private keys must be generated using cryptographically secure random generators. | Predictable key attacks |
| **SR-05** | Private keys must never be stored in plaintext at the backend, in transit, or in local logs. | Key theft from storage, logging systems |
| **SR-06** | Recovery must work without granting administrators any access to patient encryption keys. | Zero-knowledge recovery constraint |
| **SR-07** | Doctors must only receive wrapped DEKs for individually and explicitly approved records. | Unauthorized clinical data access |
| **SR-08** | The patient Android application and the doctor web portal must use cryptographically interoperable formats. | Implementation bugs causing silent decryption failures |
| **SR-09** | No PHI may appear in plaintext in AAD, database metadata columns, filenames, or audit logs. | Metadata leakage to backend operators |
| **SR-10** | Access grants must be authenticated by the patient's ECDSA signing key. | Backend-mediated MITM on DEK wrapping |

### 4.2 Cryptographic Primitive Non-Negotiables

| Primitive | Minimum Standard | Rationale |
| :--- | :--- | :--- |
| Symmetric encryption | AES-256-GCM (NIST SP 800-38D) | Maximum interoperability, FIPS-approved, native on both platforms |
| Asymmetric key agreement | ECDH with NIST P-256 (`secp256r1`) | 100% native on Android JCA and W3C WebCrypto |
| Digital signatures | ECDSA with NIST P-256 and SHA-256 | 100% native on both platforms; separate key pair from ECDH |
| Key derivation | HKDF-SHA-256 (RFC 5869) | Standard, composable, domain-separable |
| Recovery phrase | BIP-39, 256-bit entropy, 24 words | Maximum entropy, standardized, audited libraries exist |
| Random generation | `java.security.SecureRandom` (Android), `crypto.getRandomValues()` (Browser) | Platform-provided CSPRNG; no third-party RNG |

---

## 5. TRUST BOUNDARIES

### 5.1 Trust Boundary Definitions

```mermaid
flowchart TB
    subgraph PATIENT_TRUST["Patient Trust Boundary (Android Device)"]
        PAT_UI["Jetpack Compose UI"]
        SQLCIPHER["Local Encrypted Cache\n(SQLCipher + Keystore KEK)"]
        AKS["Android Keystore\n(Hardware TEE / StrongBox where available)"]
        PAT_CRYPTO["Client Crypto Engine\n(Kotlin JCA — ECDH + ECDSA + AES-GCM)"]
    end

    subgraph DOCTOR_TRUST["Doctor Trust Boundary (Web Browser Tab)"]
        DOC_UI["React Web Application"]
        WEB_CRYPTO["W3C Web Crypto API\n(ECDH + ECDSA + AES-GCM — In-Memory)"]
        IDB["IndexedDB\n(Passphrase-Wrapped Key Store)"]
    end

    subgraph UNTRUSTED_CLOUD["Untrusted Cloud Boundary (Supabase / Zero-Knowledge Relay)"]
        POSTGRES["PostgreSQL\n(Ciphertext Blobs, Wrapped DEKs,\nPublic Keys Only)"]
        RLS["Row Level Security Policies"]
        STORAGE["Private Storage Bucket\n(Encrypted Binary Blobs Only)"]
        EDGE["Edge Functions\n(Access Control Enforcement)"]
    end

    PAT_UI <--> PAT_CRYPTO
    PAT_CRYPTO <--> AKS
    PAT_CRYPTO <--> SQLCIPHER

    DOC_UI <--> WEB_CRYPTO
    WEB_CRYPTO <--> IDB

    PAT_CRYPTO -.->|"Encrypted Blobs + Wrapped DEKs\n+ Signed Grant Packages\n(TLS 1.3)"| UNTRUSTED_CLOUD
    UNTRUSTED_CLOUD -.->|"Encrypted Blobs + Wrapped DEKs\n+ Signed Grant Packages\n(TLS 1.3)"| WEB_CRYPTO

    style UNTRUSTED_CLOUD fill:#ffebee,stroke:#c62828,stroke-width:2px
    style PATIENT_TRUST fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style DOCTOR_TRUST fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
```

### 5.2 Trust Axioms

| Entity | Trust Level | Justification |
| :--- | :--- | :--- |
| Patient Android Device | **Trusted** (conditionally) | The root trust anchor. If the device OS is compromised, all security guarantees fail. |
| Android Keystore (StrongBox) | **Strongly Trusted** | Hardware-isolated TEE; resistant to software-level key extraction |
| Android Keystore (TEE-only, no StrongBox) | **Moderately Trusted** | Software attacks may be possible on rooted devices without StrongBox |
| Android Keystore (software fallback) | **Weakly Trusted** | Available on minSdk 24 devices without TEE; acceptable for prototype, inadequate for production on sensitive data |
| Doctor's Browser | **Trusted for Session** | No persistent key storage in browser memory between sessions; risk from extensions and XSS |
| Supabase Backend | **Untrusted** | Treated as a hostile storage relay. Must never see plaintext PHI or private keys |
| Supabase Database | **Untrusted** | An admin query must reveal only ciphertext, public keys, and opaque metadata |
| Supabase Storage | **Untrusted** | Stores binary ciphertext blobs only |
| Network (TLS 1.3) | **Transport-Trusted** | TLS provides channel confidentiality; end-to-end application-layer encryption provides defense-in-depth |
| Admin Account | **Partially Trusted** | Can certify doctor public keys but must not be able to decrypt patient records |

---

## 6. THREAT MODEL

### 6.1 Threat Actors

| Actor | Capability | Motivation |
| :--- | :--- | :--- |
| **Rogue Backend Administrator** | Full database and storage read access | Curiosity, coercion, compelled disclosure |
| **External Attacker (Database Breach)** | Dumps entire PostgreSQL database and storage | Financial gain, blackmail, targeted attacks |
| **Malicious / Impersonated Doctor** | Registers as a doctor to harvest records | Financial gain, stalking, industrial espionage |
| **Physical Device Thief** | Physical access to unlocked or locked Android phone | Financial gain, targeted information theft |
| **Network MITM** | Intercepts TLS traffic (requires CA compromise or rogue access point) | Targeted surveillance |
| **Backend MITM on Key Exchange** | Backend with write access substitutes public keys | Active attack on doctor sharing handshake |
| **XSS Attacker on Doctor Portal** | Injects JavaScript into doctor's browser session | Scrape decrypted DOM content, steal session tokens |
| **Malicious Recovery Phrase Witness** | Observed patient writing down recovery phrase | Direct vault takeover if device also stolen |

### 6.2 Threat Matrix (26 Threats)

| ID | Threat | Mechanism | Defense | Residual Risk | Severity |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | Rogue admin reads plaintext records | Queries PostgreSQL tables and storage | All blobs are AES-256-GCM ciphertext; admin sees only random bytes | File size metadata visible (reveals approximate document type) | LOW after mitigation |
| T-02 | Database breach — full dump | Attacker obtains all rows and storage objects | Same as T-01 | Same as T-01 | LOW after mitigation |
| T-03 | Plaintext PHI in database columns | App stores OCR text, diagnosis in cleartext fields | ECMP encrypts all clinical fields before upload; Section 13 | Existing app stores plaintext in Room DB today — not mitigated until implementation | CRITICAL (current state) |
| T-04 | Plaintext PHI in AAD | V1 stored `file_category` and `plaintext_sha256` in unencrypted AAD | V2 AAD contains only record_id, patient_id, format_version, timestamp | None after V2 implementation | HIGH (V1 design error) |
| T-05 | Backend administrator derives `K_recovery` via `K_auth` token | Backend stores `SHA256(K_auth)` derived from recovery seed | V2 eliminates `K_auth` entirely; Supabase JWT is completely independent | None after V2 implementation | CRITICAL (V1 design error) |
| T-06 | Public key substitution (backend MITM) | Backend replaces doctor's `PK_doctor_ecdh` with attacker key | Admin ECDSA certification + patient ECDSA grant signature + optional OOB fingerprint | Compromise of admin signing key | MEDIUM |
| T-07 | Impersonated doctor | Rogue registers with fake credentials | Admin verifies medical license before certifying key | Admin can be deceived by convincing forgeries | MEDIUM |
| T-08 | AES-GCM nonce reuse | Same nonce + same key → XOR of plaintexts leaked | Independent per-document DEKs make cross-document nonce collision irrelevant; fresh CSPRNG nonce per encrypt | Defective CSPRNG | LOW |
| T-09 | Patient device theft | Thief gains access to phone | Keystore KEK requires biometric; SQLCipher encrypts Room DB; app-level PIN/biometric gate | Device-level zero-day, coerced biometric | MEDIUM |
| T-10 | Recovery phrase theft | Attacker sees patient's written phrase | Recovery phrase alone is insufficient without backend auth credentials (Supabase password) to download backup | Patient reuses password; backup downloaded before patient can respond | HIGH |
| T-11 | Compromised doctor ECDH private key | Doctor's browser or device is compromised | Revoke doctor's access; patient re-wraps DEKs for new doctor key | Records decrypted before revocation are unrecoverable | HIGH |
| T-12 | Doctor downloads DEK and stores offline | Doctor saves decrypted records before revocation | Revocation prevents future downloads; audit log records access events | Unpreventable after authorized decryption | MEDIUM (by design) |
| T-13 | XSS on doctor portal | Injected script reads decrypted DOM | Strict CSP (no inline scripts), Subresource Integrity (SRI), no third-party scripts | Zero-day XSS bypassing CSP | MEDIUM |
| T-14 | IndexedDB key theft on doctor browser | Malicious extension reads IndexedDB | Doctor key wrapped with PBKDF2-derived master passphrase; non-extractable CryptoKey preferred | Extension with `nativeMessaging` permissions or OS-level DB access | MEDIUM |
| T-15 | Replay attack on wrapped DEK | Attacker replays old wrapped DEK packet | RLS enforces `expiry > NOW()` using server timestamp; nonce and expiry bound into AAD | Server clock skew; use server-side `now()` in RLS only | LOW |
| T-16 | Offline cached wrapped DEK used after revocation | Doctor has local copy of wrapped DEK | Revocation removes DEK from backend; doctor's cached copy remains valid locally | Irrevocable if DEK was locally cached by doctor before revocation | MEDIUM (documented limitation) |
| T-17 | Traffic analysis — file size fingerprinting | File size reveals document type (80MB = MRI, 200KB = lab) | Optional padding to nearest multiple of 512KB (Section 30, deferred decision) | Cannot be fully eliminated without padding | LOW |
| T-18 | Brute-force of 24-word recovery phrase | Attacker tries dictionary of BIP-39 phrases | 256-bit entropy = 2²⁵⁶ search space. Computationally infeasible. | Weak passphrase chosen by patient (optional 25th word not recommended) | NEGLIGIBLE |
| T-19 | SQLite database theft from rooted device | App data directory extracted by root | SQLCipher encrypts the entire database with Keystore-derived key | Rooted device with software-backed Keystore (no TEE) | MEDIUM |
| T-20 | Android Backup exfiltration | `adb backup` or cloud backup extracts app data | Backup agent must exclude key material; `android:allowBackup` must be managed carefully | Current app has `allowBackup=true` with empty exclusion rules — not mitigated until implementation | HIGH (current state) |
| T-21 | Malicious Recovery Phrase Witness + stolen device | Attacker knows phrase AND has device | Recovery phrase alone does not access the vault — Supabase Auth credentials also required to download the backup envelope | Credential reuse or social engineering | HIGH |
| T-22 | Compromised Admin Root Signing Key | Attacker signs rogue doctor public keys | Out-of-band fingerprint verification by patient; admin key stored offline (recommended but UNVERIFIED for current deployment) | Admin key compromise enables MITM on new access grants | HIGH |
| T-23 | Clock skew on session expiry | Client clock manipulated to extend session window | RLS uses PostgreSQL `now()` (server time) for all expiry comparisons; client-supplied timestamps rejected | NTP synchronization failure on server | LOW |
| T-24 | Supabase free tier pause (inactivity) | Backend becomes unavailable after 7 days inactivity | App operates fully offline using local SQLCipher cache for all previously downloaded records | Records not yet downloaded are unavailable during outage | LOW |
| T-25 | OCR data transmitted to cloud AI without consent | AI summarization sends plaintext document to third-party model | On-device OCR and AI by default; cloud AI only with explicit in-flow patient consent; plaintext never transmitted without consent | Consent bypass bug in implementation | HIGH |
| T-26 | Mock authentication bypasses in release build | `FirebaseAuthService` fail-open returns mock session for "Sarah Jenkins" on any exception | Must be guarded by `BuildConfig.DEBUG` check before implementation begins | Current codebase has zero `BuildConfig.DEBUG` guards — confirmed vulnerability | CRITICAL (current state) |

---

## 7. RECOMMENDED ARCHITECTURE OVERVIEW

### 7.1 System Topology

```mermaid
flowchart TB
    subgraph TIER0["Tier 0: Cold Recovery Source (Offline)"]
        ENT["256-bit CSPRNG Entropy"]
        MNEMONIC["24-Word BIP-39 Recovery Phrase\n(Air-Gapped Physical Custody)"]
        ENT --> MNEMONIC
    end

    subgraph TIER1["Tier 1: Patient Key Pairs (Device-Resident)"]
        PAT_ECDH_PRV["SK_patient_ecdh\nP-256 ECDH Private Key\n(Encrypted by KEK-Local)"]
        PAT_ECDH_PUB["PK_patient_ecdh\nP-256 ECDH Public Key\n(Published to Backend)"]
        PAT_ECDSA_PRV["SK_patient_sign\nP-256 ECDSA Private Key\n(Encrypted by KEK-Local)"]
        PAT_ECDSA_PUB["PK_patient_sign\nP-256 ECDSA Public Key\n(Published to Backend)"]
    end

    subgraph TIER2["Tier 2: Key Encryption Keys"]
        KEK_LOCAL["KEK-Local\nAES-256-GCM\nAndroid Keystore (Biometric-Bound)"]
        KEK_RECOVERY["KEK-Recovery\nAES-256-GCM\nDerived from Mnemonic via BIP-39+HKDF\n(Ephemeral — Only During Backup/Restore)"]
    end

    subgraph TIER3["Tier 3: Document Encryption Keys"]
        DEK1["DEK-1\nAES-256 (Random CSPRNG)\nRecord-Specific"]
        DEK2["DEK-2\nAES-256 (Random CSPRNG)\nRecord-Specific"]
        DEKn["DEK-n\nAES-256 (Random CSPRNG)\nRecord-Specific"]
    end

    subgraph TIER4["Tier 4: Sharing Envelopes (Backend-Resident)"]
        ENV_PAT["Patient Envelope\nDEK wrapped with PK_patient_ecdh\nvia Ephemeral-Static ECDH+HKDF"]
        ENV_DOC["Doctor Envelope\nDEK wrapped with PK_doctor_ecdh\nSigned by SK_patient_sign"]
    end

    MNEMONIC -.->|"BIP-39+HKDF\n(Ephemeral during restore)"| KEK_RECOVERY
    KEK_RECOVERY -.->|"Encrypts/Decrypts"| PAT_ECDH_PRV
    KEK_RECOVERY -.->|"Encrypts/Decrypts"| PAT_ECDSA_PRV

    KEK_LOCAL --> PAT_ECDH_PRV
    KEK_LOCAL --> PAT_ECDSA_PRV
    PAT_ECDH_PRV --> PAT_ECDH_PUB
    PAT_ECDSA_PRV --> PAT_ECDSA_PUB

    DEK1 --> ENV_PAT
    DEK1 --> ENV_DOC
    PAT_ECDH_PUB --> ENV_PAT
```

---

## 8. KEY HIERARCHY — COMPLETE SPECIFICATION

### 8.1 Complete 10-Key Hierarchy Table

| Key ID | Key Name | Abbreviation | Algorithm | Storage Location | Lifetime | Usage Restriction | Extractable? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **K-01** | Recovery Entropy | — | 256-bit random (BIP-39 encoded as 24 words) | Offline physical paper only | Lifetime of vault | Root seed for cold recovery only. Never transmitted electronically. | N/A — plaintext on paper |
| **K-02** | Patient ECDH Private Key | `SK_patient_ecdh` | ECDH · NIST P-256 | Encrypted blob in app `filesDir` (protected by KEK-Local) | Vault lifecycle | Key agreement (DEK wrapping) only. Must never be used for signing. | Encrypted export only |
| **K-03** | Patient ECDH Public Key | `PK_patient_ecdh` | ECDH · NIST P-256 · SPKI | Backend `profiles` table | Vault lifecycle | Received by others for encrypting DEKs to patient. | Public — stored backend |
| **K-04** | Patient ECDSA Signing Key | `SK_patient_sign` | ECDSA · NIST P-256 · SHA-256 | Encrypted blob in app `filesDir` (protected by KEK-Local) | Vault lifecycle | Signing access grant packages only. Must never be used for key agreement. | Encrypted export only |
| **K-05** | Patient ECDSA Verify Key | `PK_patient_sign` | ECDSA · NIST P-256 · SHA-256 · SPKI | Backend `profiles` table | Vault lifecycle | Verification of grant packages by doctors. | Public — stored backend |
| **K-06** | Hardware Key Encryption Key | `KEK-Local` | AES-256-GCM | Android Keystore (TEE/StrongBox) | Device lifecycle | Encrypts K-02 and K-04 at rest. Biometric-gated. Never exported. | Non-exportable |
| **K-07** | Recovery Key Encryption Key | `KEK-Recovery` | AES-256-GCM (derived via BIP-39 + HKDF-SHA-256) | Ephemeral in-memory only | Ephemeral (seconds during backup/restore) | Encrypts backup envelope containing K-02 and K-04. Derived fresh from mnemonic each use. | Non-persistent |
| **K-08** | Document Encryption Key | `DEK` | AES-256-GCM | Encrypted in `record_access_keys` table (never plaintext at backend) | Per-document (until document deleted or re-encrypted) | Encrypts document binary payload and ECMP metadata blob. | Encrypted export only |
| **K-09** | Doctor ECDH Private Key | `SK_doctor_ecdh` | ECDH · NIST P-256 | Browser memory (session) or IndexedDB (passphrase-wrapped) | Doctor-defined lifetime | Key agreement for DEK unwrapping only. Never used for signing. | Session-memory or encrypted |
| **K-10** | Doctor ECDH Public Key | `PK_doctor_ecdh` | ECDH · NIST P-256 · SPKI | Backend `doctors` table (admin-certified) | Doctor-defined lifetime | Published for patients to wrap DEKs for doctor access. | Public — stored backend |

> [!NOTE]
> **On Doctor ECDSA Keys**: Doctor signing/verification keys are described in Section 14. The 10-key hierarchy above covers the cryptographic primitives that require implementation in Phase 1–2. Doctor ECDSA keys are part of Phase 3 (bidirectional signature verification).

### 8.2 Key Separation Enforcement Rules

The following rules are non-negotiable during implementation:

1. `SK_patient_ecdh` (K-02) must be generated with JCA `KeyPairGenerator` configured for `KeyAgreement` purposes and WebCrypto `{name: "ECDH"}`. It must **never** be passed to a signing API.
2. `SK_patient_sign` (K-04) must be generated with JCA `KeyPairGenerator` configured for `Signature` purposes and WebCrypto `{name: "ECDSA"}`. It must **never** be passed to a key agreement API.
3. The same private key scalar **must not** be used for both ECDH and ECDSA, even if the underlying curve is identical. These are separate key objects with separate key material.
4. When storing serialized key pairs, label each with its algorithm type in the filename or metadata (`ecdh_keypair.bin`, `ecdsa_keypair.bin`) to prevent accidental cross-purpose use.

---

## 9. RECOVERY PHRASE SPECIFICATION (BIP-39)

### 9.1 Entropy Generation and Mnemonic Construction

Health Vault adopts **BIP-39** (Bitcoin Improvement Proposal 39) for mnemonic generation, using 256-bit entropy which produces a 24-word phrase.

**Step-by-step construction:**

1. **Entropy Generation**:
   $$\text{ENT} \leftarrow \text{SecureRandom.nextBytes}(32) \quad \text{(32 bytes = 256 bits)}$$

2. **Checksum**:
   $$CS = \text{First 8 bits of SHA-256(ENT)} \quad \text{(ENT\_bits / 32 = 256 / 32 = 8 checksum bits)}$$

3. **Bit concatenation**:
   $$\text{BITS} = ENT_{256\,\text{bits}} \,\|\, CS_{8\,\text{bits}} = 264\,\text{bits total}$$

4. **Word mapping**:
   $$\text{Split BITS into 24 chunks of 11 bits each} \quad (264 / 11 = 24)$$
   $$\text{Word}_i = \text{BIP39\_WORDLIST}[\text{Chunk}_i] \quad \text{for} \; i \in [0, 23]$$
   Each chunk $\in [0, 2047]$ indexes the 2,048-word BIP-39 English wordlist.

5. **Classification**: `[Confirmed Standard: BIP-0039]`

### 9.2 Seed Derivation Chain

> [!IMPORTANT]
> **BIP-39 Passphrase Policy**: The optional BIP-39 25th-word passphrase is **disabled by default** in Health Vault. If enabled, a forgotten passphrase causes permanent vault loss even if the 24-word phrase is known. The risk of accidental permanent data loss for non-technical users outweighs the marginal security benefit of the passphrase for most threat models. Passphrase support may be added as an advanced feature in a future version with explicit risk disclosure.

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient (Device UI)
    participant Crypto as Client Cryptographic Engine
    participant Store as Supabase Backend (Untrusted)

    Note over Crypto: Phase 1 — Mnemonic Generation (Onboarding Only)
    Crypto->>Crypto: ENT = CSPRNG(32 bytes)
    Crypto->>Crypto: CS = SHA256(ENT)[0:8 bits]
    Crypto->>Crypto: 24 Words = BIP39_WORDLIST[(ENT||CS).split(11-bit chunks)]
    Crypto->>Patient: Display 24 Words
    Note over Patient: Patient writes on paper, stores offline

    Note over Crypto: Phase 2 — Key Derivation (Onboarding or Restore)
    Crypto->>Crypto: Seed_512 = PBKDF2-HMAC-SHA512(mnemonic, "mnemonic", c=2048, dkLen=64)
    Crypto->>Crypto: PRK = HKDF-Extract(Salt="HealthVault-V2-Master-Salt", IKM=Seed_512)
    Crypto->>Crypto: KEK_Recovery = HKDF-Expand(PRK, Info="healthvault-v2-kek-recovery", L=32)
    Note over Crypto: KEK_Recovery used only to encrypt/decrypt SK_patient_ecdh and SK_patient_sign

    Note over Crypto: Phase 3 — Backup Envelope (Upload to Untrusted Backend)
    Crypto->>Crypto: Nonce_bkp = CSPRNG(12 bytes)
    Crypto->>Crypto: PlaintextBundle = PKCS8(SK_patient_ecdh) || PKCS8(SK_patient_sign)
    Crypto->>Crypto: Ciphertext = AES-256-GCM(KEK_Recovery, Nonce_bkp, PlaintextBundle, AAD_bkp)
    Note over Crypto: AAD_bkp = {version:2, format:"healthvault-key-bundle", patient_id_hash:SHA256(patient_id)}
    Crypto->>Store: Upload {version, nonce_bkp, ciphertext, AAD_bkp}
    Note over Store: Backend holds only ciphertext. KEK_Recovery is NEVER transmitted.
    Note over Crypto: KEK_Recovery immediately zeroed from memory after use
```

### 9.3 Key Derivation Function Chain

$$\text{Seed}_{512} = \text{PBKDF2-HMAC-SHA512}(\text{mnemonic}, \text{"mnemonic"}, c=2048, L=64)$$

$$\text{PRK} = \text{HKDF-Extract}(\text{Salt} = \text{"HealthVault-V2-Master-Salt"}, \text{IKM} = \text{Seed}_{512})$$

$$\text{KEK-Recovery} = \text{HKDF-Expand}(\text{PRK}, \text{Info} = \text{"healthvault-v2-kek-recovery"}, L = 32)$$

**Domain separation guarantees**: Each `Info` label is globally unique to Health Vault V2. Future key types derived from the same PRK must use unique `Info` strings. No two keys may share an `Info` label.

### 9.4 Backend Authentication Independence

> [!IMPORTANT]
> **V2 Change from V1**: The recovery phrase and all cryptographic keys derived from it (`KEK-Recovery`, both patient key pairs) have **zero relationship** to backend authentication credentials.
>
> - Backend authentication uses standard **Supabase Auth** (email/password JWT or OAuth).
> - The patient's Supabase password is entirely independent of the recovery phrase.
> - Forgetting the Supabase password allows standard email-based password reset without touching the encryption key hierarchy.
> - Knowing the recovery phrase but not the Supabase password: patient cannot download the backup envelope from the backend.
> - Knowing the Supabase password but not the recovery phrase: patient cannot decrypt the backup envelope.
> - Both are required for full cold recovery. This is an intentional two-factor recovery design.

### 9.5 Backup Envelope Schema (V2)

The encrypted backup envelope stored in the backend conforms to:

```json
{
  "schema_version": 2,
  "format": "healthvault-key-bundle",
  "kdf_spec": {
    "phase1": "BIP-39 (256-bit entropy, 24 words)",
    "phase2": "PBKDF2-HMAC-SHA512 (salt='mnemonic', iterations=2048, dkLen=64)",
    "phase3": "HKDF-SHA-256 (RFC 5869) (salt='HealthVault-V2-Master-Salt', info='healthvault-v2-kek-recovery', L=32)"
  },
  "aad": {
    "version": 2,
    "format": "healthvault-key-bundle",
    "patient_id_hash": "SHA-256 of patient_id (hex)"
  },
  "nonce_base64": "<12 random bytes, Base64>",
  "ciphertext_base64": "<AES-256-GCM(KEK_Recovery, nonce, PKCS8(SK_patient_ecdh)||PKCS8(SK_patient_sign), AAD) + 16-byte tag, Base64>"
}
```

> [!NOTE]
> `patient_id_hash` in AAD is a SHA-256 of the patient's Supabase `auth.uid`. It is not PHI — it is an opaque cryptographic identifier used to bind the backup envelope to the correct account and prevent cross-account envelope substitution attacks. The hash is computed deterministically and cannot be used to reverse-identify the patient without possessing the original `auth.uid`.

### 9.6 Mnemonic Lifecycle Workflows (13 Scenarios)

Refer to Section 21 (Disaster Recovery) for all 13 mnemonic-related lifecycle workflows covering device loss, phrase loss, phrase compromise, and device reset.

---

## 10. ANDROID KEYSTORE STRATEGY

### 10.1 Hardware Backing Classification

| Hardware State | Availability | Key Security | Health Vault Policy |
| :--- | :--- | :--- | :--- |
| **StrongBox (dedicated HSM chip)** | Android 9+ on Pixel 2+ and select flagships | Highest — physical tamper-resistant | Preferred. Use when available. |
| **TEE only (no StrongBox)** | Most Android 7+ devices | High — software isolation in trusted execution environment | Acceptable for production |
| **Software-backed (no TEE)** | Old/low-end devices, emulators, some minSdk 24 targets | Moderate — vulnerable on rooted devices | Acceptable for development; warn user in production |

**Detection code concept** (not to be implemented until approved):
```kotlin
// Detect if KEK-Local is hardware-backed after generation
val keyInfo = keyFactory.getKeySpec(privateKey, KeyInfo::class.java)
val isHardwareBacked = keyInfo.isInsideSecureHardware
```

### 10.2 KEK-Local Generation Specification

`KeyGenParameterSpec` for the Hardware Key Encryption Key (`KEK-Local`, K-06):

```kotlin
// DESIGN SPECIFICATION — DO NOT IMPLEMENT UNTIL APPROVED
KeyGenParameterSpec.Builder(
    "HealthVault_V2_KEK_Local",
    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setKeySize(256)
    .setUserAuthenticationRequired(true)
    .setUserAuthenticationParameters(
        300, // 5-minute validity window after biometric auth
        KeyProperties.AUTH_BIOMETRIC_STRONG or KeyProperties.AUTH_DEVICE_CREDENTIAL
    )
    .setInvalidatedByBiometricEnrollment(true)
    .setIsStrongBoxBacked(true)   // Try StrongBox first; handle StrongBoxUnavailableException
    .build()
```

> [!NOTE]
> `setIsStrongBoxBacked(true)` will throw `StrongBoxUnavailableException` on devices without a StrongBox chip. The implementation must catch this exception and fall back to TEE-only key generation without StrongBox.

### 10.3 Biometric Binding and Invalidation

- `setUserAuthenticationRequired(true)`: The KEK-Local can only be used (for encryption/decryption operations) after the user has authenticated within the specified validity window.
- `setInvalidatedByBiometricEnrollment(true)`: If a new fingerprint is enrolled in Android Settings, the KEK-Local becomes permanently invalid. This prevents an attacker who obtains an unlocked phone from registering their own fingerprint to gain ongoing access.
- **Consequence**: A legitimately enrolled new fingerprint by the patient (e.g., after injury changes fingerprint characteristics) will invalidate the KEK-Local. The patient must use the recovery phrase to restore access.

### 10.4 Backup and Export Rules

| Rule | Specification |
| :--- | :--- |
| KEK-Local export | **Prohibited**. Android Keystore marks this key as non-exportable. It never leaves the hardware boundary. |
| KEK-Local Android Backup | **Must be excluded** from Android Auto Backup and `adb backup`. Configure `android:allowBackup="false"` or implement a `BackupAgent` that explicitly excludes key material. |
| `SK_patient_ecdh` local file | Encrypted with KEK-Local. File is stored in `context.filesDir` (app-private directory). Should be excluded from backup (or the backup of the ciphertext blob is acceptable since it cannot be decrypted without KEK-Local). |
| Keystore key rotation on new device | On a new device (recovery), a new KEK-Local is generated fresh in the new device's Keystore. The old device's KEK-Local is permanently inaccessible. |

---

## 11. DOCUMENT ENCRYPTION PROTOCOL

### 11.1 DEK Generation

For every individual medical record:

$$\text{DEK} \leftarrow \text{SecureRandom.nextBytes}(32) \quad \text{(32 bytes = 256 bits)}$$

Each DEK is unique to exactly one record. DEKs are never reused, shared between records, or derived from other keys.

**Classification**: `[Confirmed Standard: NIST SP 800-133 Rev. 2]`

### 11.2 Content Encryption

| Parameter | Value | Reference |
| :--- | :--- | :--- |
| Algorithm | AES-256-GCM | NIST SP 800-38D |
| Key | DEK (256 bits) | K-08 |
| Nonce | 12 bytes (96 bits), independently CSPRNG-generated per encryption invocation | NIST SP 800-38D §5.2.1.1 |
| Authentication Tag | 128 bits (16 bytes), appended to ciphertext | NIST SP 800-38D |
| Plaintext | Full binary document content (PDF, JPEG, PNG, DICOM, etc.) | — |

### 11.3 Redesigned Associated Authenticated Data (AAD)

> [!IMPORTANT]
> **V2 Change from V1**: The AAD does not contain any PHI, document type, or content-derived values.

The AAD for document content encryption binds the ciphertext to its structural position without leaking any clinical information:

$$\text{AAD}_{\text{doc}} = \text{CanonicalJSON}\left(\left\{ \text{"v"}: 2, \text{"rid"}: \text{record\_id}, \text{"pid"}: \text{patient\_id\_hash}, \text{"ts"}: \text{created\_at\_unix} \right\}\right)$$

| AAD Field | Type | Sensitive? | Purpose |
| :--- | :--- | :--- | :--- |
| `v` | Integer (2) | No | Binds AAD to V2 format version. Prevents V1 ciphertext from being accepted by a V2 decryptor. |
| `rid` | UUID | No | Binds ciphertext to its specific record ID. Prevents an attacker from swapping ciphertexts between records. |
| `pid` | Opaque hash | No | Binds ciphertext to its patient. Prevents cross-patient substitution. `SHA-256(patient_supabase_uid)` |
| `ts` | Unix timestamp | No | Binds the envelope to its creation time. Prevents replay of old ciphertexts as new records. |

**Explicitly Excluded from AAD** (corrected from V1):
- ~~`file_category`~~ — PHI; moved inside ECMP (Section 13)
- ~~`plaintext_sha256`~~ — Enables known-plaintext and deduplication attacks; removed entirely

### 11.4 Encryption Output Wire Format

The complete encrypted record package written to Supabase Storage:

```
[Header: 4 bytes — Format Magic "HV02"]
[Nonce_doc: 12 bytes]
[AAD_length: 4 bytes, big-endian]
[AAD_doc: variable UTF-8 bytes]
[Ciphertext: variable bytes]
[GCM Tag: 16 bytes — appended to ciphertext by JCA/WebCrypto]
```

> [!NOTE]
> Both Android JCA (`Cipher.doFinal()` with GCM) and W3C WebCrypto (`crypto.subtle.encrypt` with AES-GCM) automatically append the 16-byte authentication tag to the ciphertext buffer. Both platforms also automatically verify and strip the tag during decryption. This behavior is identical on both platforms — no manual tag handling is required.

---

## 12. LARGE-FILE ENCRYPTION STRATEGY

### 12.1 File Size Threshold and Decision

| File Size | Strategy | Rationale |
| :--- | :--- | :--- |
| ≤ 50MB | Atomic AES-256-GCM (Section 11) | Standard in-memory encryption is reliable for files up to this size on modern Android devices (minSdk 24, typical RAM ≥ 2GB) |
| > 50MB | Tink `StreamingAead` — `AesGcmHkdfStreaming` | Out-of-memory risk on lower-end devices; Tink provides audited streaming AEAD |

> [!NOTE]
> This threshold is conservative and should be validated against actual device behavior during the testing phase. The 50MB limit may be lowered to 20MB if OOM crashes are observed on low-end minSdk 24 devices during testing.

### 12.2 Tink StreamingAead Specification

**Why Tink `AesGcmHkdfStreaming` and not custom chunking (V1 error corrected)**:

V1 proposed a custom 1MB chunk AEAD scheme. This was rejected in Review Pass 2 because:
1. The custom nonce derivation scheme (`BaseNonce_8bytes || BigEndianUInt32(i)`) had no published security proof or independent audit.
2. Final-chunk detection via AAD flag is fragile; implementation errors allow chunk truncation attacks.
3. The Google Tink `AesGcmHkdfStreaming` construction is formally specified, externally audited, and provides mathematically proven resistance to chunk reordering, truncation, and splicing attacks.

**Tink `AesGcmHkdfStreaming` parameters for Health Vault**:

| Parameter | Value |
| :--- | :--- |
| Algorithm | `AES_256_GCM_HKDF_1MB` (or `AES_256_GCM_HKDF_4MB` depending on memory testing) |
| Key size | 256 bits |
| HKDF hash | SHA-256 |
| Ciphertext segment size | 1MB (adjustable; Tink manages this internally) |
| Library | `com.google.crypto.tink:tink-android` |

### 12.3 Tink Current Status

**[VERIFIED, 2026-11-26]**: Google Tink (`com.google.crypto.tink:tink-android`) is **actively maintained** and not deprecated. Version 1.22.0+ is current. The deprecated library is `androidx.security:security-crypto` (EncryptedSharedPreferences/EncryptedFile) which is a different product. Direct use of the Tink library is the Google-recommended path for robust cryptographic operations requiring streaming AEAD.

> [!WARNING]
> **Library Version Pinning**: Do not use `tink-android:1.15.0` as listed in V1 — this is an outdated pinned version. The implementation must reference the current stable version at implementation time, verify it against the official Google Maven repository, and check the GitHub release notes for any breaking API changes.

---

## 13. METADATA PROTECTION — ENCRYPTED CLINICAL METADATA PACKAGE (ECMP)

### 13.1 Definition

All clinical metadata fields that constitute PHI are bundled into an **Encrypted Clinical Metadata Package (ECMP)** and encrypted under the same document DEK using a separate random nonce.

The ECMP plaintext structure (before encryption) is:

```json
{
  "title": "Blood Test Report — 2026-11-15",
  "ocr_text": "Full OCR transcript of the document...",
  "ai_summary": "AI-generated medical summary...",
  "diagnosis": ["Type 2 Diabetes", "Hypertension"],
  "medicines": ["Metformin 500mg", "Amlodipine 5mg"],
  "hospital_name": "City General Hospital",
  "doctor_name": "Dr. Priya Sharma",
  "tags": ["endocrinology", "annual-checkup"],
  "notes": "Patient's personal notes about this record",
  "file_category": "Blood Tests",
  "record_date": "2026-11-15"
}
```

> [!IMPORTANT]
> `file_category` has been moved **inside** the ECMP (not in AAD) as required by SR-09. At the backend, the record's category is unknown to any administrator.

### 13.2 ECMP Encryption

$$\text{Nonce}_{\text{ecmp}} \leftarrow \text{CSPRNG}(12\text{ bytes})$$

$$\text{ECMP\_Ciphertext} = \text{AES-256-GCM}(\text{DEK}, \text{Nonce}_{\text{ecmp}}, \text{UTF-8}(\text{ECMP\_JSON}), \text{AAD}_{\text{ecmp}})$$

The AAD for the ECMP blob:

$$\text{AAD}_{\text{ecmp}} = \text{CanonicalJSON}\left(\left\{\text{"v"}: 2, \text{"rid"}: \text{record\_id}, \text{"type"}: \text{"ecmp"}\right\}\right)$$

The `"type": "ecmp"` field in the ECMP AAD prevents the ECMP ciphertext from being cross-substituted with the document content ciphertext (they share the same DEK but different nonces and AAD structures).

### 13.3 Backend Storage of ECMP

| Backend Column | Contains | Visible to Admin? |
| :--- | :--- | :--- |
| `encrypted_content_blob` | Storage bucket path/URL to Tink-encrypted document blob | Only the path string |
| `encrypted_metadata_blob` | Base64 of `ECMP_Ciphertext` + `Nonce_ecmp` + tag | Only ciphertext bytes |
| `content_nonce` | Base64 of `Nonce_doc` for atomic files | Yes — not sensitive |
| `metadata_nonce` | Base64 of `Nonce_ecmp` | Yes — not sensitive |
| `format_version` | Integer 2 | Yes — not sensitive |
| `created_at` | Server timestamp | Yes — metadata leak risk (see T-17) |
| `patient_id` | Supabase `auth.uid` | Yes — identifies patient account |

**Fields that MUST NOT exist in the backend as plaintext** (corrected from current app state):
- ~~`title`~~, ~~`ocr_text`~~, ~~`ai_summary`~~, ~~`diagnosis`~~, ~~`medicines`~~, ~~`hospital_name`~~, ~~`doctor_name`~~, ~~`tags`~~, ~~`notes`~~, ~~`file_category`~~

> [!CAUTION]
> The current Room database (`EncryptedRecordEntity`) stores all of the above fields as **plaintext**. This is a critical vulnerability confirmed in the codebase audit. These fields must be migrated to ECMP before any cloud synchronization is enabled.

---

## 14. DOCTOR KEY ARCHITECTURE

### 14.1 Doctor Key Pairs

Each registered doctor maintains two separate key pairs, mirroring the patient key architecture:

| Key | Algorithm | Purpose | Storage |
| :--- | :--- | :--- | :--- |
| `SK_doctor_ecdh` | ECDH · NIST P-256 | Unwrap patient-wrapped DEKs | Browser memory (session) or IndexedDB (passphrase-wrapped) |
| `PK_doctor_ecdh` | ECDH · NIST P-256 · SPKI | Published for patients to wrap DEKs for doctor access | Backend `doctors` table (admin-certified) |
| `SK_doctor_sign` | ECDSA · NIST P-256 | Sign doctor audit log entries (future phase) | Same as ECDH private key |
| `PK_doctor_sign` | ECDSA · NIST P-256 · SPKI | Verify doctor audit signatures | Backend `doctors` table (admin-certified) |

### 14.2 Doctor Key Generation (Browser)

Doctor key pairs are generated in the browser using W3C WebCrypto:

```typescript
// DESIGN SPECIFICATION — DO NOT IMPLEMENT UNTIL APPROVED

// Generate ECDH key pair
const ecdhKeyPair = await crypto.subtle.generateKey(
  { name: "ECDH", namedCurve: "P-256" },
  true,  // extractable: required to persist the key
  ["deriveKey", "deriveBits"]
);

// Generate ECDSA key pair (separate key object)
const ecdsaKeyPair = await crypto.subtle.generateKey(
  { name: "ECDSA", namedCurve: "P-256" },
  true,
  ["sign", "verify"]
);
```

### 14.3 Doctor Key Persistence

| Option | Mechanism | Security | UX |
| :--- | :--- | :--- | :--- |
| **Session memory only** | `CryptoKey` objects in JS heap; cleared on tab close | Highest — no persistence means no theft risk | Poor — doctor must re-import key on every session |
| **IndexedDB + passphrase-wrapped** | `PK_doctor_ecdh` exported as SPKI; `SK_doctor_ecdh` exported as PKCS8, encrypted with PBKDF2-AES-GCM master passphrase, stored in IndexedDB | Moderate — vulnerable to XSS and malicious extensions | Good — doctor enters passphrase once per session |

**V2 Recommendation**: IndexedDB passphrase-wrapped storage (Option B) with the following safeguards:
- Use `crypto.subtle.importKey` with `extractable: false` for the working `CryptoKey` object (even if the initial export was extractable, the imported working key should be non-extractable where possible).
- Use PBKDF2 with at minimum 310,000 iterations (OWASP 2024 minimum for SHA-256) to derive the IndexedDB wrapping key.
- The doctor's passphrase must never be stored anywhere.
- Implement automatic session timeout after 30 minutes of inactivity, clearing the in-memory `CryptoKey` objects.

---

## 15. PUBLIC KEY AUTHENTICITY AND MITM PREVENTION

### 15.1 The MITM Problem

When a patient wraps a DEK for a doctor, they retrieve the doctor's public key (`PK_doctor_ecdh`) from the backend. A malicious backend operator (or attacker with database write access) could substitute a different public key — causing the patient to encrypt the DEK for the attacker rather than the doctor.

### 15.2 V2 Multi-Layer Defense

```mermaid
flowchart TD
    A["Doctor generates P-256 ECDH + ECDSA key pairs\nin browser"] --> B["Doctor submits PK_doctor_ecdh + PK_doctor_sign\nto backend along with medical license credentials"]
    B --> C["Admin verifies medical license\n(manual or automated)"]
    C --> D["Admin signs: ECDSA-P256-SHA256 over\n(doctor_id || license_number || PK_doctor_ecdh || PK_doctor_sign)"]
    D --> E["Backend stores: PK_doctor_ecdh, PK_doctor_sign,\nadmin_signature, admin_key_fingerprint"]
    E --> F["Patient Android app downloads doctor record"]
    F --> G["Patient app verifies admin_signature\nusing hardcoded admin root public key"]
    G --> H{Signature valid?}
    H -->|Yes| I["Optional: Display key fingerprint to patient\nPatient may verify OOB with doctor"]
    H -->|No| J["REJECT — Do not perform ECDH\nDisplay: 'Doctor verification failed'"]
    I --> K["Patient performs ECDH + wraps DEK\nSigns entire grant package with SK_patient_sign"]
```

### 15.3 Trust Layers

| Layer | Mechanism | Failure Mode |
| :--- | :--- | :--- |
| **Layer 1**: Admin certification | Admin ECDSA signature over doctor's public keys | Admin key compromise, admin is malicious |
| **Layer 2**: Patient ECDSA grant signature | Patient signs entire access grant package (DEK envelope + metadata) with `SK_patient_sign` | Patient key compromise |
| **Layer 3**: OOB fingerprint verification (optional) | Patient verifies `SHA-256(PK_doctor_ecdh)[0:8]` displayed in-app against fingerprint shown in doctor's verified portal profile | Requires out-of-band channel integrity |

> [!NOTE]
> Layer 3 (OOB fingerprint) is optional and cannot be made mandatory without significantly degrading UX. It is recommended as an "advanced verification" option for patients who want maximum assurance.

### 15.4 Admin Root Signing Key Security

> [!WARNING]
> The admin root public key is hardcoded in the Android app binary. This is a known limitation: an attacker who can modify the app binary (e.g., via a repackaged APK) can replace the admin root key. This is mitigated by:
> - Play Integrity API verification at app startup [UNVERIFIED — requires implementation]
> - Certificate pinning on the Supabase backend connection [UNVERIFIED — requires implementation]
> - Periodic admin key rotation with app update distribution
>
> The Admin Root Signing Key itself must be kept in cold storage (hardware security key, offline device) and must never reside on the backend server.

---

## 16. BROWSER KEY PROTECTION

### 16.1 Non-Extractable CryptoKey

The W3C WebCrypto API provides a `non_extractable` flag when importing keys:

```typescript
// When importing for use, prefer non-extractable
const workingKey = await crypto.subtle.importKey(
  "pkcs8",
  decryptedPrivKeyBytes,
  { name: "ECDH", namedCurve: "P-256" },
  false,  // extractable: false — cannot be re-exported from JS
  ["deriveKey", "deriveBits"]
);
```

A non-extractable `CryptoKey` object cannot be exported back to raw bytes from JavaScript. This provides partial protection against XSS attacks that try to exfiltrate key material — the attacker can use the key for cryptographic operations within the browser tab's context, but cannot extract the bytes.

### 16.2 XSS Limitations

> [!WARNING]
> Even non-extractable `CryptoKey` objects do not fully protect against XSS. An attacker with arbitrary JavaScript execution in the doctor's browser can:
> - Call `crypto.subtle.decrypt()` using the non-extractable key on any ciphertext they supply.
> - Read the decrypted DOM content of any medical records currently displayed.
> - Exfiltrate the decrypted plaintext through network requests.
>
> This is a fundamental browser security limitation. The mitigation is a strict Content Security Policy (CSP) that prevents inline scripts, eval, and third-party script injection.

### 16.3 Content Security Policy Requirements

The doctor portal must deploy a strict CSP at minimum:

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  style-src 'self';
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
  form-action 'self';
  upgrade-insecure-requests;
```

No `unsafe-inline`, `unsafe-eval`, or wildcard source origins are permitted.

### 16.4 Session Key Lifetime

- In-memory `CryptoKey` objects must be cleared (by releasing references and allowing garbage collection) when:
  - The doctor logs out.
  - The session timeout occurs (30 minutes of inactivity recommended).
  - The browser tab is closed.
- No medical records or decrypted key material may be persisted in `localStorage`, `sessionStorage`, or cookies.

---

## 17. PATIENT CONSENT AND ACCESS GRANTS

### 17.1 Access Grant Package Structure

When a patient approves a doctor's access request, the patient's device constructs an **Access Grant Package (AGP)**:

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient (Android App)
    participant Cloud as Supabase (Untrusted Relay)
    actor Doctor as Doctor (React Web Browser)

    Note over Doctor: 1. Doctor Onboarding
    Doctor->>Doctor: Generate (SK_doctor_ecdh, PK_doctor_ecdh) via crypto.subtle ECDH
    Doctor->>Doctor: Generate (SK_doctor_sign, PK_doctor_sign) via crypto.subtle ECDSA
    Doctor->>Cloud: Submit PK_doctor_ecdh, PK_doctor_sign + license credentials
    Cloud->>Cloud: Admin verifies license, signs (doctor_id || PK_doctor_ecdh || PK_doctor_sign)

    Note over Doctor,Patient: 2. Access Request
    Doctor->>Cloud: Create access_request(patient_id, doctor_id, records[], reason, duration)
    Cloud->>Patient: Push notification: "Dr. X requests access to [N] records"

    Note over Patient: 3. Patient Cryptographic Approval
    Patient->>Cloud: Download PK_doctor_ecdh + admin_signature
    Patient->>Patient: Verify admin_signature using hardcoded admin root public key
    Patient->>Patient: Retrieve DEK from local decryption (via SK_patient_ecdh)
    Patient->>Patient: Generate ephemeral ECDH keypair: (eSK_pat, ePK_pat)
    Patient->>Patient: Z = ECDH(eSK_pat, PK_doctor_ecdh)
    Patient->>Patient: KWK = HKDF-SHA256(IKM=Z, Salt=request_id_bytes, Info="healthvault-v2-doc-kwk", L=32)
    Patient->>Patient: Nonce_wrap = CSPRNG(12 bytes)
    Patient->>Patient: AAD_wrap = {v:2, rid:record_id, did:doctor_id, exp:expiry_unix}
    Patient->>Patient: Wrapped_DEK = AES-256-GCM(KWK, Nonce_wrap, DEK, AAD_wrap)
    Note over Patient: Sign the entire grant package with patient ECDSA signing key
    Patient->>Patient: Grant_Payload = {ePK_pat, Nonce_wrap, Wrapped_DEK, AAD_wrap}
    Patient->>Patient: Signature = ECDSA-P256-SHA256(SK_patient_sign, SHA256(CanonicalJSON(Grant_Payload)))
    Patient->>Cloud: Insert record_access_keys {Grant_Payload, Signature, PK_patient_sign_fingerprint}

    Note over Doctor: 4. Doctor Decryption
    Doctor->>Cloud: Query record_access_keys (RLS enforces expiry > NOW())
    Cloud->>Doctor: Return {Grant_Payload, Signature, PK_patient_sign_fingerprint}
    Doctor->>Cloud: Download PK_patient_sign using PK_patient_sign_fingerprint
    Doctor->>Doctor: Verify Signature using PK_patient_sign
    Note over Doctor: Reject grant if signature invalid — backend may have tampered
    Doctor->>Doctor: Z = ECDH(SK_doctor_ecdh, ePK_pat)
    Doctor->>Doctor: KWK = HKDF-SHA256(IKM=Z, Salt=request_id_bytes, Info="healthvault-v2-doc-kwk", L=32)
    Doctor->>Doctor: DEK = AES-256-GCM-Decrypt(KWK, Nonce_wrap, Wrapped_DEK, AAD_wrap)
    Doctor->>Doctor: Document = AES-256-GCM-Decrypt(DEK, Nonce_doc, Encrypted_Blob, AAD_doc)
    Doctor->>Cloud: Log audit event "RECORD_VIEWED" (signed by SK_doctor_sign)
```

### 17.2 Access Grant Verification by Doctor

The doctor **must verify the patient ECDSA signature** on the grant package before accepting any wrapped DEK. If the signature verification fails:
- The doctor's browser must display a warning: "This access grant could not be verified. It may have been tampered with."
- The doctor must not proceed with decryption.
- The failed verification attempt must be logged.

### 17.3 Access Duration and Expiry

- Access grants carry an explicit `expiry_unix` timestamp (server-authoritative).
- RLS policies on `record_access_keys` enforce `expiry > now()` using PostgreSQL `now()` only — never client-supplied timestamps.
- Expiry durations: doctor-requested (suggested); patient-approved (final). Patient may grant shorter or longer duration than requested.
- After expiry, the wrapped DEK remains in the database (for audit purposes) but RLS blocks all queries from the doctor.

---

## 18. BACKEND SECURITY BOUNDARIES

### 18.1 Resource Classification Table

> [!NOTE]
> This is a **conceptual classification** — not a SQL schema. No tables have been created. This documents what the backend must enforce when implemented.

| Resource Type | Classification | Backend Visibility | RLS Policy Concept |
| :--- | :--- | :--- | :--- |
| `profiles.PK_patient_ecdh` | Public cryptographic material | Visible to authenticated users who have an approved relationship | Authenticated read; patient-only write |
| `profiles.PK_patient_sign` | Public cryptographic material | Visible to authenticated doctors during active grant | Same as above |
| `doctors.PK_doctor_ecdh` | Public cryptographic material | Visible to authenticated patients for key wrapping | Authenticated read; doctor + admin write |
| `doctors.admin_signature` | Cryptographic certification | Visible alongside public key | Same as above |
| `encrypted_records.encrypted_content_blob` (storage path) | Storage path only | Backend sees only the storage object path | Authenticated patient read; no doctor read (doctor queries signed URL only during valid grant) |
| `encrypted_records.encrypted_metadata_blob` | Encrypted ciphertext | Backend sees only random bytes | Authenticated patient read; doctor read during valid grant |
| `record_access_keys.wrapped_dek` | Encrypted DEK | Backend sees only random bytes | Patient write; doctor read (grant valid + not expired); patient delete (revocation) |
| `record_access_keys.grant_signature` | Cryptographic authenticity | Visible to doctor for verification | Same read policy as wrapped_dek |
| `patient_key_backups.ciphertext` | Encrypted private key bundle | Backend sees only random bytes | Patient-only read and write |
| `audit_logs.*` | Signed audit events | Backend can read events but cannot modify without detection | Patient read; doctor read (own events); append-only write |

### 18.2 Backend Must-Never List

The following must never be stored in the backend under any circumstances:

- Plaintext private keys (`SK_patient_ecdh`, `SK_patient_sign`, `SK_doctor_ecdh`)
- Recovery phrase (K-01) or any value derived from it (`KEK-Recovery`, its PRK, or any HKDF output)
- Plaintext DEKs
- Plaintext document content
- Plaintext ECMP metadata (title, OCR text, diagnosis, medicines, etc.)
- Supabase Auth password (handled by Supabase Auth service internally — never touched by application code)

---

## 19. REVOCATION — SCOPE, LIMITATIONS, AND MITIGATIONS

### 19.1 What Revocation Achieves

| Action | Effect | Timing |
| :--- | :--- | :--- |
| Patient deletes `record_access_keys` row for a doctor | Doctor can no longer query the wrapped DEK from the backend | Immediate — next RLS check |
| RLS blocks storage access after grant expiry | Doctor can no longer download the encrypted blob | Immediate — next RLS check |
| Admin suspends doctor account | All doctor access requests and grants are blocked | Immediate — session invalidation |

### 19.2 What Revocation Cannot Achieve

> [!CAUTION]
> **Irrevocable limitations of cryptographic revocation in zero-knowledge systems**:
>
> 1. **Locally cached wrapped DEK**: If a doctor's browser cached the wrapped DEK before revocation, the doctor can derive the DEK and decrypt locally stored ciphertext blobs without querying the backend again. This is architecturally unavoidable in a system where decryption occurs at the client.
>
> 2. **Already-decrypted plaintext**: Any medical document the doctor successfully decrypted during an approved session may have been printed, screenshotted, copied to clipboard, or saved locally. Revoking access cannot "un-decrypt" this information.
>
> 3. **Memory residue**: Browser JavaScript heap may retain decrypted data temporarily until garbage collection, which cannot be forced reliably.

### 19.3 Mitigations for Revocation Limitations

| Limitation | Mitigation |
| :--- | :--- |
| Local DEK cache | Grant short access durations (maximum 24 hours by default). Doctor must re-request access after expiry. |
| Already-decrypted content | Signed audit log provides legal accountability. Doctor Terms of Service must prohibit unauthorized retention. |
| Memory residue | Implement browser-side `clearRecord()` that actively nulls decrypted byte arrays after rendering; limit DOM lifetime of decrypted content. |

---

## 20. KEY ROTATION

### 20.1 Rotation Triggers

| Trigger | Recommended Response |
| :--- | :--- |
| Device loss | Restore from recovery phrase on new device (new KEK-Local, same MVIK key pairs) |
| Suspected device compromise | Full MVIK rotation (new key pairs, re-wrap all DEKs) |
| Suspected recovery phrase compromise | Generate new mnemonic, new MVIK, re-wrap all DEKs, delete old backup envelope |
| Routine security hygiene | MVIK rotation annually (optional, recommended for high-sensitivity users) |
| Doctor key compromise | Doctor generates new key pair; admin re-certifies; patient re-wraps affected DEKs |

### 20.2 MVIK Rotation Protocol (Atomic Per-Operation)

> [!WARNING]
> MVIK rotation is NOT an atomic database transaction across all records. It is a staged, per-document operation. The implementation must handle partial completion gracefully (crash recovery, idempotent re-wrapping).

```
MVIK Rotation:
1. Generate new (SK_patient_ecdh_new, PK_patient_ecdh_new) on device
2. Generate new (SK_patient_sign_new, PK_patient_sign_new) on device
3. For each record owned by patient:
   a. Decrypt existing patient-envelope wrapped DEK using SK_patient_ecdh_old
   b. Re-wrap DEK with PK_patient_ecdh_new
   c. Update record_access_keys row for patient envelope
   d. Mark record as "rotation complete" in local state
4. Upload new backup envelope encrypted with new KEK-Recovery (derived from new mnemonic if phrase also rotated)
5. Publish PK_patient_ecdh_new, PK_patient_sign_new to backend profiles
6. Purge SK_patient_ecdh_old, SK_patient_sign_old from local storage and memory
7. Revoke all existing doctor grants (they were wrapped for patient_ecdh_old — patient must re-approve doctor access after MVIK rotation)
```

**On partial failure**: If the app crashes at step 3c, the app must resume rotation on next launch. The old private key must remain accessible until all records are confirmed re-wrapped.

---

## 21. DISASTER RECOVERY — ALL 13 SCENARIOS

### 21.1 Recovery Matrix

| # | Scenario | Cryptographic State | Recovery Procedure | Expected Outcome |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Lost phone — has 24-word phrase** | KEK-Local gone. Cloud backup intact. | Install app on new phone. Enter 24-word phrase. Derive KEK-Recovery. Download backup envelope. Decrypt SK_patient bundle. Generate new KEK-Local in new Keystore. Re-encrypt SK_patient bundle under new KEK-Local. | **Expected: Full recovery** if: (a) backup envelope not corrupted, (b) phrase was correctly recorded, (c) Supabase account is accessible |
| 2 | **Reinstalled app / cleared data** | Local Keystore keys wiped. Cloud backup intact. | Same as Scenario 1. | **Expected: Full recovery** (same conditions) |
| 3 | **Forgotten Supabase password — has recovery phrase** | Auth credentials lost. Keys intact. | Reset Supabase password via email OTP. Log in. Use in-device keys or recovery phrase to access vault. | **Expected: Full recovery** — Supabase password does not encrypt health records |
| 4 | **Forgotten Supabase password — lost phone, has phrase** | Auth credentials lost. No local keys. | Reset Supabase password via email OTP. Log in. Use recovery phrase to restore SK_patient bundle from backup envelope. | **Expected: Full recovery** (same conditions as Scenario 1) |
| 5 | **Lost recovery phrase — has active phone** | Cloud backup unrecoverable (KEK-Recovery unknown). Local Keystore holds SK_patient. | Unlock app. Navigate to Security Settings. Generate a new 24-word phrase. Derive new KEK-Recovery. Re-encrypt SK_patient bundle. Upload new backup envelope. Delete old backup envelope. | **Expected: Full recovery and re-secured** — no data loss if phone remains accessible |
| 6 | **Lost recovery phrase AND lost all devices** | SK_patient exists only in unrecoverable cloud backup. No local Keystore access. | **No recovery path exists.** | **PERMANENT DATA LOSS.** This is a strict consequence of the zero-knowledge design. No administrator, support team, or technical intervention can recover the data. |
| 7 | **Compromised recovery phrase** (attacker knows it, patient discovers) | Attacker can derive KEK-Recovery and attempt to decrypt backup if they also obtain Supabase credentials. | Immediate action on authorized phone: (1) Generate new MVIK keypair. (2) Generate new 24-word phrase. (3) Re-wrap all DEKs. (4) Upload new backup envelope. (5) Delete old envelope. (6) Change Supabase password. | **Expected: Full recovery and re-secured** if executed before attacker downloads and decrypts old backup envelope |
| 8 | **Compromised recovery phrase AND compromised Supabase password** | Attacker can download and decrypt backup envelope. | Scenario 7 steps, but executed urgently. Contact Supabase support to investigate unauthorized access via audit logs. | **At risk if attacker acts first.** Once attacker decrypts SK_patient, they can decrypt all records. |
| 9 | **Device stolen — biometric compromised (physical coercion)** | Attacker has biometric-unlocked device. | Remotely sign out of Supabase from another device (invalidates server-side sessions). Immediately execute MVIK rotation from another device using recovery phrase. | **New records secured.** Records decrypted by attacker before session invalidation are unrecoverable. |
| 10 | **Corrupted backup envelope in Supabase** | Cloud backup invalid/corrupted. | If patient has active phone: re-upload fresh backup envelope from local SK_patient. If phone also lost: unrecoverable — same as Scenario 6. | **Full recovery if phone accessible.** |
| 11 | **Complete Supabase outage / free-tier pause** | Backend unavailable. | All locally cached and downloaded records remain accessible in SQLCipher-encrypted local Room DB. No cloud sync until backend resumes. | **Full offline access to previously downloaded records.** Records not yet downloaded are unavailable during outage. |
| 12 | **Doctor key compromise** | SK_doctor_ecdh compromised. All wrapped DEKs for this doctor are exposed. | (a) Doctor generates new key pair, admin re-certifies. (b) Patient revokes all existing doctor grants. (c) Patient re-wraps DEKs for new doctor ECDH key if re-granting access. | **New grants secured.** Records decrypted using old key before revocation are exposed. |
| 13 | **Room database migration failure** | Existing Room `fallbackToDestructiveMigration()` wipes all local data. | Restore from cloud backup if available. If no backup, local records unrecoverable. | **Data loss if no cloud backup.** This is an existing code risk. `fallbackToDestructiveMigration()` must be replaced with proper migration scripts before production. |

> [!WARNING]
> **Scenario 13 — Active Risk**: The existing codebase uses `fallbackToDestructiveMigration()` in the Room database builder. This means any Room schema version mismatch in production will silently delete all local data without warning. This must be addressed before production deployment, independent of the cryptographic migration.

---

## 22. EMERGENCY ACCESS CONSIDERATIONS

### 22.1 Current Emergency Mode Status

The existing application contains an Emergency Mode feature that exposes a subset of medical information (blood type, allergies, emergency contacts) without authentication. The cryptographic architecture described in this document **does not currently integrate with Emergency Mode**.

### 22.2 Design Options (Future Work — Not Yet Decided)

| Option | Description | Tradeoff |
| :--- | :--- | :--- |
| **A: Pre-encrypted emergency card** | Patient pre-selects specific fields to include in an emergency card; these are encrypted under a separate, short-lived QR-code-based key that expires | Requires patient to maintain current emergency data; QR code could be photographed |
| **B: PIN-only emergency subset** | Emergency Mode uses a separate PIN (not the full biometric gate) to unlock a minimal medical subset stored in a separate, minimally-encrypted local database | PIN brute-force risk; weaker protection than biometric |
| **C: Unencrypted emergency card** | Emergency data stored in plaintext on device, accessible without authentication, as the current app does | Maximum accessibility in emergencies; zero encryption protection for the emergency subset |
| **D: No dedicated emergency mode** | Emergency contacts and blood type stored in an encrypted profile; first responders use standard doctor access flow with shortened approval window | Requires patient to approve; impractical in unconscious state |

> [!IMPORTANT]
> No emergency access backdoor will be introduced into the main encryption key hierarchy. Emergency access, if implemented, will use a separate, purpose-limited data structure with its own security analysis. The core medical record encryption must not be weakened.

---

## 23. OCR AND AI PRIVACY

### 23.1 Processing Policy

| Processing Type | Location | PHI Transmission | Requirement |
| :--- | :--- | :--- | :--- |
| OCR text extraction | On-device (ML Kit) | None | Default for all records |
| AI medical summarization | On-device (future Gemini Nano or equivalent) | None | Default preference |
| Cloud AI summarization | Third-party cloud API | PHI transmitted | Explicit in-flow patient consent required; must name the specific provider; consent logged |
| Federated AI learning | Differential privacy + on-device | Gradients only (not raw PHI) | Research feature; requires separate consent |

### 23.2 Consent Requirements for Cloud AI

Before any medical document content is transmitted to a cloud AI service:
1. Patient must see an explicit consent dialog naming the specific AI provider (e.g., "Google Gemini API", "OpenAI GPT-4").
2. Consent must be granular — per-document, not global.
3. Consent events must be logged in the audit log with timestamp.
4. Consent may be revoked prospectively (future records) but not retroactively (AI provider may have already processed the data).
5. The transmitted content must be identified to the patient: "The following medical text will be sent to [Provider]" — show the OCR text before transmission.

### 23.3 On-Device OCR Library

**Current**: The existing app uses a mock OCR engine (`OcrEngine.kt`) returning static strings. The proposed real implementation uses:

| Library | Package | Type | PHI Transmission |
| :--- | :--- | :--- | :--- |
| Google ML Kit Text Recognition v2 | `com.google.android.gms:play-services-mlkit-text-recognition` | On-device neural model | None — 100% offline |

> [!NOTE]
> ML Kit Text Recognition v2 downloads the neural model on first use if not bundled. For fully offline operation (useful when backend is unavailable), consider bundling the model using `com.google.mlkit:text-recognition` (bundled variant) at the cost of a larger APK.

---

## 24. CROSS-PLATFORM SERIALIZATION STANDARDS

### 24.1 Key Format Standards

| Component | Standard Format | Byte Layout | String Encoding | Android API | WebCrypto API |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ECDH Public Key** | X.509 SubjectPublicKeyInfo (SPKI) | `0x30 0x59 0x30 0x13...` (DER ASN.1) | Base64 Standard (RFC 4648) | `KeyFactory.generatePublic(X509EncodedKeySpec(bytes))` | `crypto.subtle.importKey("spki", ...)` |
| **ECDSA Public Key** | X.509 SubjectPublicKeyInfo (SPKI) | Same DER encoding | Base64 Standard (RFC 4648) | Same as above | `crypto.subtle.importKey("spki", ..., {name:"ECDSA"}, ...)` |
| **ECDH Private Key** | PKCS#8 PrivateKeyInfo | DER ASN.1 | Base64 Standard (RFC 4648) | `KeyFactory.generatePrivate(PKCS8EncodedKeySpec(bytes))` | `crypto.subtle.importKey("pkcs8", ...)` |
| **ECDSA Private Key** | PKCS#8 PrivateKeyInfo | DER ASN.1 | Base64 Standard (RFC 4648) | Same as above | `crypto.subtle.importKey("pkcs8", ..., {name:"ECDSA"}, ...)` |
| **DEK** | Raw 32 bytes | Big-endian (no structure) | Base64 Standard | `SecretKeySpec(bytes, "AES")` | `crypto.subtle.importKey("raw", ..., {name:"AES-GCM"}, ...)` |
| **Nonces** | Raw 12 bytes | Big-endian (no structure) | Base64 Standard | `GCMParameterSpec(128, bytes)` | `{iv: Uint8Array(12)}` |
| **GCM Auth Tag** | Raw 16 bytes | Appended to ciphertext | Included in ciphertext buffer | Auto-appended by `Cipher.doFinal()` | Auto-appended by `crypto.subtle.encrypt()` |
| **ECDH Shared Secret** | Raw bytes | P-256 produces 32-byte X-coordinate | Base64 (in transit only) | `KeyAgreement.generateSecret()` | `crypto.subtle.deriveBits({name:"ECDH",...}, sk, 256)` |
| **AAD** | RFC 8785 JSON Canonicalization Scheme (JCS) | UTF-8 encoded bytes | UTF-8 string | `String.toByteArray(Charsets.UTF_8)` | `TextEncoder("utf-8").encode(json)` |

### 24.2 Byte Order Notes

- **P-256 uncompressed point**: `0x04 || X (32 bytes, big-endian) || Y (32 bytes, big-endian)` = 65 bytes total. When embedded in SPKI, the DER wrapping encodes this automatically.
- **ECDH shared secret Z**: For NIST P-256, the shared secret is the X-coordinate of the shared point, 32 bytes big-endian. Android JCA `KeyAgreement.generateSecret()` returns exactly this. WebCrypto `deriveBits({name:"ECDH"}, sk, 256)` returns the same 32 bytes.
- **GCM Tag alignment**: Both JCA and WebCrypto produce ciphertext as `ciphertext_bytes || tag_bytes` (tag appended). Both expect decryption input in the same format. No manual concatenation or splitting is needed if both platforms' outputs are used as-is.

### 24.3 Cross-Platform Compatibility Test

The implementation must pass a mandatory **cross-platform roundtrip test** before any production record is encrypted:

```
Test:
1. Android: Generate P-256 ECDH key pair.
2. Android: Generate random DEK.
3. Android: Encrypt known plaintext with DEK under AES-256-GCM. Record nonce and AAD.
4. Export ciphertext, nonce, AAD, DEK as Base64 strings.
5. Browser (Node.js or headless Chrome): Import DEK using importKey("raw").
6. Browser: Decrypt using the imported DEK, nonce, AAD.
7. Assert: Decrypted bytes equal original plaintext byte-for-byte.
8. Repeat the reverse direction: Browser encrypts, Android decrypts.
```

---

## 25. DEPENDENCY REVIEW

### 25.1 Android Dependencies

| Library | Artifact ID | Purpose | License | Maintenance Status | Current Stable Version | Cost | Security Audit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Java Cryptography Architecture** | `java.security.*`, `javax.crypto.*` | P-256 ECDH, ECDSA, AES-256-GCM, SecureRandom | Built-in | Maintained by Google/Android platform | Platform-bundled | ₹0 | Android platform audit |
| **Android Keystore Provider** | `android.security.keystore.*` | Hardware-backed KEK storage, biometric gating | Built-in | Maintained by Google/Android platform | Platform-bundled | ₹0 | Android platform audit |
| **Google Tink (Android)** | `com.google.crypto.tink:tink-android` | Streaming AEAD for large files (> 50MB) | Apache 2.0 | **Actively maintained** (1.22.0+ as of 2026) | Check Maven at implementation time | ₹0 | Google Security team internal audit |
| **SQLCipher for Android** | `net.zetetic:android-database-sqlcipher` | AES-256 encryption of Room database | BSD-style | Maintained by Zetetic; community edition | Check Maven at implementation time | ₹0 | Published security audits (see zetetic.net) |
| **Google ML Kit Text Recognition** | `com.google.android.gms:play-services-mlkit-text-recognition` | 100% on-device OCR | Proprietary Free | Actively maintained by Google | Check Maven at implementation time | ₹0 | No public audit |
| **kotlin-bip39 (ECC)** | `cash.z.ecc.android:kotlin-bip39` | BIP-39 mnemonic generation and validation on Android | MIT | Actively maintained by Electric Coin Company (Zcash) | Check Maven at implementation time | ₹0 | Reviewed by Zcash security team |
| **Room (existing)** | `androidx.room:room-runtime` | Local SQLite ORM | Apache 2.0 | Actively maintained by Google/JetBrains | 2.6.x (check at implementation time) | ₹0 | Android platform audit |

> [!WARNING]
> **Library Version Policy**: Do not pin library versions in this design document. All versions listed above as examples will become outdated. At implementation time, use the current stable release, verify it on the official Maven repository or GitHub, and review the changelog for security-relevant changes since the previous version.

### 25.2 Web Browser Dependencies (Doctor Portal)

| Library | npm Package | Purpose | License | Maintenance Status | Cost | Security Audit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **W3C Web Crypto API** | `window.crypto.subtle` (built-in) | P-256 ECDH, ECDSA, HKDF, AES-256-GCM | W3C Standard | Built into all modern browsers (Chrome 37+, Firefox 34+, Safari 11+) | ₹0 | W3C specification; browser vendors |
| **@scure/bip39** | `@scure/bip39` | Audited BIP-39 mnemonic utility for browser/Node.js | MIT | Actively maintained by Paul Miller (paulmillr); zero external dependencies | ₹0 | Published independent security audit |
| **@noble/curves** | `@noble/curves` (dependency of @scure/bip39) | P-256 math primitives | MIT | Actively maintained by Paul Miller | ₹0 | Published independent security audit |

### 25.3 Deferred Dependencies (Not Recommended at This Time)

| Library | Reason Deferred |
| :--- | :--- |
| **@hpke/core** (HPKE RFC 9180) | HPKE is not natively supported in WebCrypto or Android JCA. The external library adds significant complexity and attack surface for the marginal security gain over native ECDH+HKDF+AES-GCM. Deferred to Phase 4. |
| **X25519 / ChaCha20-Poly1305** | Browser WebCrypto support is inconsistent across versions (Safari had partial support). Deferred until full cross-browser support is confirmed. |
| **RSA-OAEP** | Rejected. Excessive computational overhead, large ciphertext expansion, and no security advantage over P-256 ECDH for this use case. |

---

## 26. TEST PLAN AND OFFICIAL TEST VECTORS

### 26.1 HKDF-SHA-256 (RFC 5869 Test Vector 1)

```
IKM  = 0x0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b (22 octets)
Salt = 0x000102030405060708090a0b0c (13 octets)
Info = 0xf0f1f2f3f4f5f6f7f8f9 (10 octets)
L    = 42 octets

Expected PRK:
  077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e0

Expected OKM:
  3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865

Source: RFC 5869, Appendix A, Test Case 1
```

### 26.2 AES-256-GCM (NIST CAVP Test Case — All-Zero Key/Nonce, Empty PT)

```
Key:   0000000000000000000000000000000000000000000000000000000000000000
IV:    000000000000000000000000
PT:    (Empty — 0 bytes)
AAD:   (Empty — 0 bytes)

Expected CT:   (Empty — 0 bytes)
Expected Tag:  530f8afbc74536b9a963b4f1c4cb738b

Source: NIST CAVP GCM Test Vectors, GCMEncrypt (256-bit key)
```

### 26.3 BIP-39 Official Test Vector (256-bit Entropy) — CORRECTED FROM V1

> [!IMPORTANT]
> **V1 contained an incorrect seed value** (127 hex characters — malformed; and the bytes did not match the official Trezor reference). The correct values from the Trezor/python-mnemonic reference implementation are:

```
Entropy:   7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
           (32 bytes = 256 bits)

Mnemonic:  legal winner thank year wave sausage worth useful legal winner thank
           year wave sausage worth useful legal winner thank year wave sausage
           worth title
           (24 words — confirmed against BIP-39 wordlist)

Passphrase: "TREZOR"

Derived Seed (512-bit / 64 bytes):
  bc09fca1804f7e69da93c2f2028eb238c227f2e9dda30cd63699232578480a4
  021b146ad717fbb7e451ce9eb835f43620bf5c514db0f8add49f5d121449d3e87
  (Note: 128 hex characters = 64 bytes exactly)

Source: Trezor/python-mnemonic GitHub repository, test_vectors.json
        (SHA-256 of reference implementation confirmed by multiple independent validators)
```

### 26.4 Additional Required Test Cases

#### A. ECDH P-256 Shared Secret Consistency

Test: Generate a P-256 key pair `(SK_A, PK_A)` and `(SK_B, PK_B)`. Confirm that:
$$\text{ECDH}(SK_A, PK_B) = \text{ECDH}(SK_B, PK_A)$$

This must hold independently on Android (JCA) and in the browser (WebCrypto) using the same key material, verifying that both platforms use the same ECDH X-coordinate convention.

#### B. Cross-Platform AES-256-GCM Roundtrip

```
Procedure:
1. Android JCA: Generate random 32-byte DEK, random 12-byte nonce.
2. Android: Encrypt plaintext "Hello Health Vault Cross-Platform Test" with DEK, nonce, AAD="{\"test\":true}".
3. Record: Base64(DEK), Base64(nonce), Base64(ciphertext+tag), AAD string.
4. Browser WebCrypto: importKey("raw", Base64Decode(DEK), {name:"AES-GCM"}, false, ["decrypt"]).
5. Browser: decrypt({name:"AES-GCM", iv:Base64Decode(nonce), additionalData:TextEncoder().encode(AAD), tagLength:128}, key, Base64Decode(ciphertext+tag)).
6. Assert: TextDecoder().decode(result) === "Hello Health Vault Cross-Platform Test"
7. Repeat reverse direction (Browser encrypts → Android decrypts).
```

#### C. Negative Tests

| Test | Input Mutation | Required Result |
| :--- | :--- | :--- |
| Tag bit-flip | Flip 1 bit in the last 16 bytes of ciphertext | `AEADBadTagException` (Android) / `OperationError` (WebCrypto) |
| Ciphertext byte-flip | Flip 1 byte in ciphertext body (not tag) | Decryption must fail; zero plaintext leaked |
| AAD mismatch | Encrypt with `{v:2, rid:"aaa"}`, decrypt with `{v:2, rid:"bbb"}` | Decryption must fail |
| Truncated nonce | Supply 11-byte nonce | `InvalidAlgorithmParameterException` / `OperationError` |
| Wrong DEK | Decrypt with a different random 32-byte key | `AEADBadTagException` / `OperationError` |

#### D. ECDH Key Type Separation Test

Attempt to use an ECDH key pair for ECDSA signing:
- Expected: `InvalidKeyException` on Android JCA
- Expected: `InvalidAccessError` on WebCrypto

Attempt to use an ECDSA key pair for ECDH key agreement:
- Expected: Same class of exception on both platforms

Both tests must fail with an exception. If they do not fail, the key separation enforcement is broken.

---

## 27. CONCEPTUAL BACKEND DATA MODEL

> [!NOTE]
> This is a **resource classification table only** — not a SQL schema. No tables, columns, indexes, or policies have been created. This section documents the conceptual data resources that must exist and their security requirements. Actual SQL design is deferred to the implementation phase.

### 27.1 Resource Types

| Resource | Description | Access Pattern | Zero-Knowledge Requirement |
| :--- | :--- | :--- | :--- |
| `patient_profiles` | Patient account identity, public keys (ECDH + ECDSA), display name | Read: authenticated users with relationship. Write: patient only | Public keys are non-sensitive. Display name should be encrypted [UNVERIFIED — may be acceptable as plaintext for MVP] |
| `doctor_profiles` | Doctor account identity, public keys (ECDH + ECDSA), admin certification signature | Read: authenticated patients. Write: doctor + admin | Admin signature must be verifiable by Android app |
| `encrypted_records` | Per-document metadata: storage path, encrypted ECMP blob, nonces, format version, timestamps | Read: patient owner. Write: patient only. Limited read by doctors during active grant | No plaintext PHI in any column |
| `record_access_keys` | Per-document per-recipient: wrapped DEK, ephemeral public key, nonce, expiry, grant signature | Read: patient owner + authorized doctor. Write: patient. Delete (revoke): patient | Wrapped DEK is ciphertext; grant signature is non-sensitive |
| `patient_key_backups` | Encrypted backup of patient ECDH + ECDSA private key bundle | Read/Write: patient only | Stored ciphertext only; KEK-Recovery never transmitted |
| `access_requests` | Doctor access request records (pre-approval) | Read: patient + requesting doctor. Write: doctor (create), patient (approve/reject) | Reason field may be PHI — consider encrypting with PK_patient_ecdh |
| `audit_logs` | Cryptographically signed records of key operations and document access events | Read: patient (own records). Append: patient + doctor (own events). No deletion | Log entries should include: actor, action, timestamp, record_id. No plaintext PHI in log entries |
| `encrypted_blobs` (storage) | Binary encrypted document files in private storage bucket | Read: patient (own records) via signed URL. Doctor via signed URL during valid grant | Storage contains only Tink-encrypted binary blobs; filename must not be PHI |

### 27.2 Row Level Security Concepts

For each resource, the RLS policy must enforce:
- **Patients see only their own data** (by `patient_id = auth.uid()`).
- **Doctors see only records for which an active, non-expired, patient-approved grant exists**.
- **Expiry is always enforced using server `now()`** — never client-supplied timestamps.
- **Audit logs are append-only** — no row may be updated or deleted by any user.
- **Admin can certify doctors but cannot read patient records or wrapped DEKs**.

---

## 28. IMPLEMENTATION ROADMAP

### 28.1 Phased Implementation Plan

```mermaid
flowchart LR
    P1["Phase 1\nCryptographic Engine\nModules\n\nKotlin: JCA ECDH, ECDSA,\nAES-GCM, HKDF, BIP-39\nTypeScript: WebCrypto equivalents\nTest vectors passing"] --> P2["Phase 2\nKeystore + Recovery\nProtocol\n\nKEK-Local generation\nSK storage pipeline\nBIP-39 onboarding flow\nBackup envelope upload"]
    P2 --> P3["Phase 3\nDocument Encryption\nPipeline\n\nDEK generation\nECMP serialization\nAtomic AES-GCM encrypt\nTink StreamingAead\nRoom → SQLCipher migration"]
    P3 --> P4["Phase 4\nDoctor Sharing\nEngine\n\nDoctor portal key gen\nECDH grant protocol\nRLS policies\nRevocation flows\nAudit log signing"]
    P4 --> P5["Phase 5\nSecurity Hardening\n\nRelease build guards\nBackup exclusion rules\nCSP deployment\nPenetration test\nBuildConfig.DEBUG fixes"]
```

### 28.2 Phase Details

| Phase | Duration Estimate | Critical Dependencies | Key Risk |
| :--- | :--- | :--- | :--- |
| **Phase 1** | 2-3 weeks | None — isolated modules | Incorrect test vector interpretation |
| **Phase 2** | 2-3 weeks | Phase 1 complete; Supabase project provisioned | Keystore biometric invalidation on fingerprint change |
| **Phase 3** | 3-4 weeks | Phase 2 complete; existing Room database | Room schema migration; SQLCipher integration breaking changes |
| **Phase 4** | 3-4 weeks | Phase 3 complete; Doctor portal scaffolded | ECDH cross-platform format mismatch |
| **Phase 5** | 1-2 weeks | Phase 4 complete | App signing configuration for release; Play Integrity API setup |

### 28.3 Pre-Implementation Blockers

The following **must be resolved before any Phase 1 code is written**:

1. **Remove mock authentication bypass** in `FirebaseAuthService.kt` — the fail-open catch block returning "Sarah Jenkins" session must be removed unconditionally, not gated on `BuildConfig.DEBUG`.
2. **Confirm Supabase project setup** — free tier provisioned and inactivity-pause policy acknowledged.
3. **Agree on Doctor Portal hosting** — where the React app will be deployed (Supabase hosting, Vercel free tier, Netlify free tier, or Firebase Hosting free tier).
4. **Agree on Admin Root Key custody** — who generates and holds the admin signing key; cold storage policy must be defined before doctor onboarding can begin.
5. **Room migration plan** — existing database uses `fallbackToDestructiveMigration()`; a migration script must be written and tested before the SQLCipher integration changes the schema.

---

## 29. SECURITY LIMITATIONS

The following limitations are **permanent and architectural**. No implementation decision can remove them without fundamentally changing the system design:

1. **Client endpoint compromise nullifies all security**: A device running a compromised OS, kernel rootkit, or memory scraper can intercept keys and plaintext in memory before or after cryptographic operations. Zero-knowledge encryption protects data at rest and in transit, not on a compromised endpoint.

2. **Revocation is prospective only**: A doctor who has decrypted records during an authorized session may have retained local copies. Revoking access removes future access but cannot "un-decrypt" already-decrypted content.

3. **Traffic metadata is visible to backend**: While document content and all clinical metadata are encrypted, the backend can observe: upload timestamps, encrypted blob sizes, number of records per patient, doctor access frequency, and geographic IP addresses. File size is a partial fingerprint for document type (large files are likely imaging studies).

4. **Hardware-backed Keystore is not guaranteed**: On minSdk 24 devices without TEE (Trusted Execution Environment), the Android Keystore falls back to software implementation. This reduces but does not eliminate key extraction risk on rooted devices.

5. **BIP-39 passphrase (25th word) disabled by default**: If the optional passphrase is ever enabled in a future version, a forgotten passphrase causes permanent vault loss even if the 24-word phrase is preserved and correct.

6. **Admin root signing key is a trust anchor**: If the Admin Root Signing Key (which certifies doctor public keys) is compromised, an attacker can certify rogue doctor public keys and perform MITM attacks on future DEK wrapping. Mitigation: patient OOB fingerprint verification; admin key cold storage; periodic rotation with app updates.

7. **XSS on doctor portal enables session-scoped attack**: Despite non-extractable `CryptoKey` objects and strict CSP, a successful XSS attack during an active doctor session can read decrypted document content from the DOM.

8. **Loss of recovery phrase AND all devices is permanently unrecoverable**: This is a non-negotiable consequence of the zero-knowledge architecture. No administrator, cloud service, or future technology can recover a vault in this state.

---

## 30. UNRESOLVED DECISIONS

The following architectural choices require explicit stakeholder decision before implementation:

| Decision | Options | Recommendation | Impact if Delayed |
| :--- | :--- | :--- | :--- |
| **D-01**: Doctor Portal hosting platform | Supabase Hosting (beta), Vercel free tier, Netlify free tier, Firebase Hosting free tier | Vercel free tier (100GB bandwidth, TLS, custom domain, CSP headers configurable) | Phase 4 blocked |
| **D-02**: Document padding for size obfuscation | A: Pad to nearest 512KB multiple; B: No padding (default) | B (no padding) — minimizes storage use against Supabase 1GB free limit | Phase 3 decision |
| **D-03**: Doctor portal session key storage | A: Session memory only (no persistence); B: IndexedDB + passphrase-wrapped | B — better UX; doctor enters passphrase once per session | Phase 4 decision |
| **D-04**: Emergency access feature design | A: Encrypted emergency card (QR); B: PIN-only subset; C: Plaintext emergency card (current); D: No dedicated emergency mode | C (maintain current behavior) until dedicated analysis completed | Does not block core encryption |
| **D-05**: BIP-39 25th word (passphrase) | A: Disabled (default); B: Advanced toggle with explicit warning | A — disabled by default | Phase 2 decision |
| **D-06**: Admin Root Signing Key custody | A: Hot key on backend; B: Cold key on hardware token (Yubikey); C: Multi-party signing threshold | B — Yubikey or equivalent hardware token; admin signs only via authenticated admin portal | Phase 4 blocked without this |
| **D-07**: Minimum file size for Tink StreamingAead | A: 20MB threshold; B: 50MB threshold; C: Always use Tink | B (50MB) pending device testing | Phase 3 decision |
| **D-08**: ML Kit OCR model bundled vs. dynamic download | A: Bundled (larger APK, fully offline); B: Dynamic download on first use | A (bundled) for reliability | Phase 3 decision |
| **D-09**: PBKDF2 iterations for IndexedDB key wrapping | A: 310,000 (OWASP 2024 minimum for SHA-256); B: 600,000 (conservative headroom) | A for MVP, upgrade to B in Phase 5 | Phase 4 decision |
| **D-10**: Access grant reason field encryption | A: Store reason in plaintext; B: Encrypt reason with PK_patient_ecdh | B — reason may contain PHI ("Cardiology Consult for chest pain") | Phase 4 decision |

---

## 31. AUTHORITATIVE REFERENCES

### Cryptographic Standards

| Standard | Title | Authority | Relevance |
| :--- | :--- | :--- | :--- |
| FIPS 197 | Advanced Encryption Standard (AES) | NIST | Core symmetric cipher |
| NIST SP 800-38D | Recommendation for Block Cipher Modes: Galois/Counter Mode (GCM) | NIST | AES-GCM specification |
| NIST SP 800-56A Rev. 3 | Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography | NIST | ECDH P-256 key agreement |
| NIST SP 800-57 Part 1 Rev. 5 | Recommendation for Key Management | NIST | Key separation, lifetime, usage |
| NIST SP 800-131A Rev. 2 | Transitioning the Use of Cryptographic Algorithms and Key Lengths | NIST | Algorithm-specific key usage restrictions |
| NIST SP 800-133 Rev. 2 | Recommendation for Cryptographic Key Generation | NIST | DEK generation requirements |
| FIPS 186-4 | Digital Signature Standard (DSS) | NIST | ECDSA P-256 |
| RFC 5869 | HMAC-based Extract-and-Expand Key Derivation Function (HKDF) | IETF | HKDF specification and test vectors |
| RFC 5480 | Elliptic Curve Cryptography Subject Public Key Information | IETF | P-256 SPKI encoding |
| RFC 5915 | Elliptic Curve Private Key Structure | IETF | PKCS#8 encoding for EC keys |
| RFC 8032 | Edwards-Curve Digital Signature Algorithm (EdDSA) | IETF | Reference — not used in V2, deferred |
| RFC 8785 | JSON Canonicalization Scheme (JCS) | IETF | Canonical JSON for AAD |
| RFC 9180 | Hybrid Public Key Encryption (HPKE) | IETF | Reference — deferred to Phase 4 |
| BIP-0039 | Mnemonic code for generating deterministic keys | Bitcoin BIPs | Recovery phrase standard |
| BIP-0032 | Hierarchical Deterministic Wallets | Bitcoin BIPs | HD key derivation — referenced but not used directly |
| W3C Web Cryptography API | Web Cryptography API Specification | W3C | Browser-side crypto primitives |

### Implementation References

| Reference | URL / Source | Relevance |
| :--- | :--- | :--- |
| Android Keystore System | developer.android.com/training/articles/keystore | KEK-Local implementation guidance |
| Android BiometricPrompt | developer.android.com/training/sign-in/biometric-auth | Biometric authentication binding |
| Google Tink GitHub | github.com/google/tink | Streaming AEAD library |
| SQLCipher for Android | zetetic.net/sqlcipher/sqlcipher-for-android | Local database encryption |
| cash.z.ecc.android:kotlin-bip39 | github.com/zcash/kotlin-bip39 | Android BIP-39 library |
| @scure/bip39 | github.com/paulmillr/scure-bip39 | Browser BIP-39 library |
| Trezor BIP-39 Test Vectors | github.com/trezor/python-mnemonic | Official BIP-39 test vectors |
| OWASP Password Storage Cheat Sheet (2024) | cheatsheetseries.owasp.org | PBKDF2 iteration count recommendations |
| Supabase Row Level Security | supabase.com/docs/guides/database/postgres/row-level-security | RLS design reference |

---

*End of SECURITY_KEY_MANAGEMENT_V2.md — Architecture Specification V2.0*
*All changes from V1 are catalogued in `SECURITY_KEY_MANAGEMENT_V2_CHANGELOG.md`*
*Implementation is prohibited until this document receives explicit engineering approval.*
