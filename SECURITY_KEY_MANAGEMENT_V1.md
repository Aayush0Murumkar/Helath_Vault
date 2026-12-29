# HEALTH VAULT — MASTER VAULT KEY & CRYPTOGRAPHIC KEY MANAGEMENT ARCHITECTURE SPECIFICATION
**Document Identifier:** `SECURITY_KEY_MANAGEMENT_V1.md`  
**Classification:** Cryptographic Architecture & Technical Specification  
**Status:** PROPOSED / DESIGN-ONLY (Awaiting Engineering Approval)  
**Author:** Senior Application Security Architect & Cryptography Engineer  
**Target Systems:** Patient Android App (Kotlin/Compose), Doctor Web Portal (React/TypeScript), Backend (Supabase/PostgreSQL)  
**Budget Constraint:** Strictly Free Services Only ($0.00 / Month)

---

## 1. EXECUTIVE SUMMARY

Health Vault is designed as a zero-knowledge personal health record (PHR) and emergency medical access platform. This specification establishes the mathematical, architectural, and operational foundation for all cryptographic operations across the patient Android application, the doctor web application, and the cloud storage backend.

### 1.1 Core Architectural Axioms
1. **Zero-Knowledge Cloud Boundary**: The backend (Supabase / PostgreSQL / Cloud Storage) functions exclusively as an untrusted blind storage repository and access relay. Plaintext medical documents, unencrypted clinical metadata, and unencrypted private keys **never** exist on or traverse backend infrastructure.
2. **Elimination of Single Device-Bound Keys**: The existing Android application's reliance on a single, non-exportable Android Keystore symmetric AES key is replaced with an **Asymmetric Envelope Cryptographic Key Hierarchy**.
3. **Multi-Party Cross-Platform Interoperability**: Cryptographic key exchange seamlessly bridges native Android (Kotlin / JCA) and web browsers (React / TypeScript / W3C Web Crypto API) using established, standard curves and parameterizations.
4. **Deterministic Independent Document Keys**: Every clinical record is encrypted under its own cryptographically isolated, random 256-bit Data Encryption Key (DEK). Revoking or sharing access operates at document-level granularity.
5. **Zero-Cost Operation ($0.00/mo)**: All cryptographic primitives execute locally on client hardware (Android SoC TEE/StrongBox and browser client CPUs), requiring no paid Hardware Security Modules (HSMs), paid Key Management Services (KMS), or proprietary hosted software.

### 1.2 System Topology & Trust Boundaries

```mermaid
flowchart TB
    subgraph PATIENT_TRUST_BOUNDARY["Patient Trust Boundary (Android Device)"]
        PAT_UI["Jetpack Compose UI"]
        SQLCIPHER["Local Encrypted Cache (SQLCipher)"]
        ANDROID_KEYSTORE["Android Keystore (Hardware TEE / StrongBox)"]
        PAT_CRYPTO["Client Cryptographic Engine (Kotlin / JCA)"]
    end

    subgraph DOCTOR_TRUST_BOUNDARY["Doctor Trust Boundary (Web Browser)"]
        DOC_UI["React Web Application"]
        WEB_CRYPTO["W3C Web Crypto API (In-Memory Processing)"]
        DOC_KEYSTORE["IndexedDB (Passphrase-Encrypted Key Store)"]
    end

    subgraph UNTRUSTED_CLOUD_BOUNDARY["Untrusted Cloud Boundary (Supabase / Zero-Knowledge Relay)"]
        POSTGRES["PostgreSQL (Ciphertext Metadata & Wrapped Keys Only)"]
        RLS["Row Level Security Policies"]
        STORAGE["Private Bucket (Ciphertext Blobs Only)"]
    end

    PAT_UI <--> PAT_CRYPTO
    PAT_CRYPTO <--> ANDROID_KEYSTORE
    PAT_CRYPTO <--> SQLCIPHER

    DOC_UI <--> WEB_CRYPTO
    WEB_CRYPTO <--> DOC_KEYSTORE

    PAT_CRYPTO -.->|Encrypted Blobs & Wrapped DEKs| UNTRUSTED_CLOUD_BOUNDARY
    UNTRUSTED_CLOUD_BOUNDARY -.->|Encrypted Blobs & Wrapped DEKs| WEB_CRYPTO

    style UNTRUSTED_CLOUD_BOUNDARY fill:#ffebee,stroke:#c62828,stroke-width:2px;
    style PATIENT_TRUST_BOUNDARY fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    style DOCTOR_TRUST_BOUNDARY fill:#e1f5fe,stroke:#0277bd,stroke-width:2px;
```

---

## 2. FINAL PROPOSED KEY HIERARCHY

Health Vault employs a **4-tier hybrid envelope key hierarchy** separating cold recovery, identity, storage protection, and document encryption:

```mermaid
flowchart TD
    subgraph TIER0["Tier 0: Cold Recovery Source"]
        ENT["256-bit CSPRNG Entropy\n(SecureRandom / crypto.getRandomValues)"]
        MNEMONIC["24-Word BIP-39 Recovery Phrase\n(Air-Gapped Physical Custody)"]
        ENT --> MNEMONIC
    end

    subgraph TIER1["Tier 1: Master Vault Identity Keypair (MVIK)"]
        MVIK_PRV["Patient Private Key (SK_patient)\nNIST P-256 (secp256r1)"]
        MVIK_PUB["Patient Public Key (PK_patient)\nSubjectPublicKeyInfo (SPKI)"]
        MNEMONIC -.->|BIP-39 + PBKDF2 + HKDF-SHA256| MVIK_PRV
        MVIK_PRV --> MVIK_PUB
    end

    subgraph TIER2["Tier 2: Device-Local Storage & Cloud Backup Envelopes"]
        KEK_LOCAL["Hardware KEK (Android Keystore)\nAES-256-GCM + Biometric Auth Bound"]
        KEK_BACKUP["Cloud Recovery Key (K_recovery)\nAES-256-GCM Derived from Mnemonic"]
        KEK_LOCAL -->|Encrypts & Protects for Daily App Use| MVIK_PRV
        KEK_BACKUP -->|Encrypts for Zero-Knowledge Backup| MVIK_PRV
    end

    subgraph TIER3["Tier 3: Document Encryption Keys (DEKs)"]
        DEK1["Record 1 DEK\nAES-256 (Random CSPRNG)"]
        DEK2["Record 2 DEK\nAES-256 (Random CSPRNG)"]
        DEKn["Record n DEK\nAES-256 (Random CSPRNG)"]
    end

    subgraph TIER4["Tier 4: Recipient Sharing Envelopes"]
        DOC_KEY["Doctor Public Key (PK_doctor)\nVerified NIST P-256 (SPKI)"]
        WRAPPED_PAT["Patient Envelope (record_access_keys)\nEncrypted with PK_patient"]
        WRAPPED_DOC["Doctor Envelope (record_access_keys)\nEncrypted with PK_doctor via Ephemeral-Static ECDH"]
    end

    MVIK_PUB --> WRAPPED_PAT
    DEK1 --> WRAPPED_PAT
    DEK1 --> WRAPPED_DOC
    DOC_KEY --> WRAPPED_DOC
```

### 2.1 Hierarchy Definitions & Technical Specifications

| Key Tier | Key Name | Algorithm & Primitive | Storage Location | Lifetime | Security Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | **Recovery Secret** | 256-bit CSPRNG Entropy / BIP-39 (24 words) | Offline / Physical Paper | Lifetime of vault (until rotated) | Root secret for cold vault restoration if all user devices are lost or destroyed. |
| **Tier 1** | **Master Vault Identity Keypair (MVIK)** | NIST P-256 (`secp256r1`) ECDH/ECDSA | Private: App sandbox (encrypted). Public: Supabase `profiles`. | Vault lifecycle | Patient's asymmetric cryptographic identity for encrypting DEKs and digital signatures. |
| **Tier 2a** | **Hardware Key Encryption Key (KEK-Local)** | AES-256-GCM | Android Keystore (`AndroidKeyStore`) | Device lifecycle (tied to TEE/StrongBox) | Protects $SK_{\text{patient}}$ at rest on Android; strictly gates key usage behind biometric auth. |
| **Tier 2b** | **Backup Key Encryption Key (KEK-Recovery)** | AES-256-GCM | Ephemeral memory during backup/restore | Ephemeral | Encrypts $SK_{\text{patient}}$ before uploading the zero-knowledge encrypted backup blob to Supabase. |
| **Tier 3** | **Data Encryption Key (DEK)** | AES-256-GCM (NIST SP 800-38D) | Encrypted inside `record_access_keys` | Per individual medical record | Encrypts binary document payload, OCR transcripts, AI summaries, and clinical metadata. |
| **Tier 4** | **Key Wrapping Key (KWK)** | AES-256-GCM derived via HKDF-SHA256 | Ephemeral in-memory only | Ephemeral (during sharing handshake) | Wraps the DEK for a specific verified doctor using ephemeral-static ECDH shared secrets. |

---

## 3. MASTER VAULT KEY LIFECYCLE

### 3.1 Key Generation
The patient's Master Vault Identity Keypair (MVIK) is generated on-device during onboarding:
1. **Generator**: `java.security.KeyPairGenerator` configured for the `EC` algorithm using standard curve `secp256r1` (NIST P-256).
2. **Entropy Source**: `java.security.SecureRandom` (backed by Linux `/dev/urandom` and kernel entropy pools).
3. **Key Components**:
   - **Private Key ($SK_{\text{patient}}$)**: 256-bit scalar integer $d \in [1, n-1]$.
   - **Public Key ($PK_{\text{patient}}$)**: Uncompressed curve point $Q = d \times G$, serialized as a 65-byte ANSI X9.63 byte array (`0x04 || X || Y`) or standard SubjectPublicKeyInfo (SPKI) DER, encoded in Base64.
4. **Classification**: `[Confirmed Standard: FIPS 186-4 / SEC 1 / RFC 5480]`

### 3.2 Key Protection via Android Keystore
To protect $SK_{\text{patient}}$ at rest against memory scrapers and root compromises:
1. An AES-256 symmetric key named `HealthVault_Master_KEK` is generated directly inside the `AndroidKeyStore` hardware provider.
2. `KeyGenParameterSpec.Builder` enforces:
   ```kotlin
   val keyGenSpec = KeyGenParameterSpec.Builder(
       "HealthVault_Master_KEK",
       KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
   )
       .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
       .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
       .setKeySize(256)
       .setUserAuthenticationRequired(true)
       .setUserAuthenticationParameters(
           30, // seconds validity window
           KeyProperties.AUTH_BIOMETRIC_STRONG or KeyProperties.AUTH_DEVICE_CREDENTIAL
       )
       .setInvalidatedByBiometricEnrollment(true)
       .build()
   ```
3. **Hardware Isolation**: The private key $SK_{\text{patient}}$ is serialized into standard PKCS#8 DER format, encrypted under `HealthVault_Master_KEK` using AES-256-GCM, and stored in the application's private app directory (`context.filesDir`).
4. **Biometric Invalidation**: If an adversary obtains an unlocked phone and registers a new fingerprint in Android OS settings, `setInvalidatedByBiometricEnrollment(true)` immediately renders `HealthVault_Master_KEK` permanently unrecoverable, protecting the vault.
5. **Classification**: `[Confirmed Standard: Android KeyStore TEE/StrongBox Integration]`

### 3.3 Master Key Rotation Protocol
If a patient rotates their MVIK (e.g., following device loss or proactive security hygiene):
1. **New Keypair Generation**: Android generates a new P-256 keypair $(SK_{\text{patient\_new}}, PK_{\text{patient\_new}})$.
2. **Re-Wrapping Existing DEKs**:
   - The app loads all active `record_access_keys` envelopes owned by the patient.
   - For each document, it decrypts the document's $DEK$ using $SK_{\text{patient\_old}}$.
   - It re-wraps $DEK$ using $PK_{\text{patient\_new}}$.
   - It updates `record_access_keys` in Supabase in a single atomic transaction.
3. **Backup Re-Encryption**: $SK_{\text{patient\_new}}$ is encrypted under $K_{\text{recovery}}$ and overwrites the backup table.
4. **Old Key Decommissioning**: Once all records are re-wrapped, $SK_{\text{patient\_old}}$ is purged from memory and secure storage.
5. **Classification**: `[Recommended Design Decision]`

---

## 4. RECOVERY PHRASE PROTOCOL

Health Vault adopts the **BIP-39** specification for encoding and recovering the Master Vault Identity Keypair, reinforced with explicit domain separation.

### 4.1 Random Entropy Generation & Mnemonic Construction
1. **Entropy Generation**: Exactly 256 bits (32 bytes) of cryptographically secure random entropy ($ENT$) is generated:
   $$\text{ENT} \leftarrow \text{SecureRandom.nextBytes}(32)$$
2. **Checksum Calculation**: Compute $\text{SHA-256}(ENT)$. Take the first 8 bits ($CS = ENT / 32 = 8$ bits) of the hash.
3. **Mnemonic Mapping**:
   - Concatenate $ENT$ and $CS$ to yield $256 + 8 = 264$ bits.
   - Split the 264 bits into 24 chunks of 11 bits each ($264 / 11 = 24$).
   - Each 11-bit integer ($0 \le v \le 2047$) maps to the official BIP-39 English wordlist (2,048 standardized words).
4. **Classification**: `[Confirmed Standard: BIP-0039]`

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient (Device UI)
    participant Crypto as Client Cryptographic Engine
    participant Store as Supabase Backend

    Note over Crypto: 1. Entropy Generation
    Crypto->>Crypto: ENT = CSPRNG(32 bytes / 256 bits)
    Crypto->>Crypto: CS = First 8 bits of SHA-256(ENT)
    Crypto->>Crypto: 24 Words = Wordlist[(ENT || CS) split into 11-bit chunks]
    Crypto->>Patient: Display 24 Words (Patient records on offline paper custody)

    Note over Crypto: 2. Key Derivation Protocol
    Crypto->>Crypto: Seed512 = PBKDF2(HMAC-SHA512, Mnemonic, "mnemonic" + Passphrase, c=2048, dkLen=64)
    Crypto->>Crypto: PRK = HKDF-Extract(Salt="HealthVault-Master-Salt-v1", IKM=Seed512)
    Crypto->>Crypto: K_recovery = HKDF-Expand(PRK, Info="healthvault-mvik-backup-aes256-gcm", L=32)
    Crypto->>Crypto: K_auth = HKDF-Expand(PRK, Info="healthvault-mvik-auth-token", L=32)

    Note over Crypto: 3. Backup Envelope Generation
    Crypto->>Crypto: Nonce = CSPRNG(12 bytes)
    Crypto->>Crypto: AAD = JSON({ version: 1, key_fingerprint: SHA256(PK_patient), created_at: Timestamp })
    Crypto->>Crypto: Ciphertext = AES-256-GCM(K_recovery, Nonce, SK_patient, AAD)
    Crypto->>Store: Upload Encrypted Envelope { Nonce, Ciphertext, AAD, AuthToken=SHA256(K_auth) }
    Note over Store: Backend stores blob. Backend has ZERO access to K_recovery or Mnemonic!
```

### 4.2 Seed & Key Derivation Functions
> [!IMPORTANT]
> **Cryptographic Clarification on HKDF vs Password-Based KDFs**:
> A randomly generated 256-bit recovery secret possesses maximum entropy ($2^{256}$ search complexity). It does not suffer from dictionary attack vulnerabilities. However, because human passphrases may be combined with it, and to guarantee exact standards compatibility:
> 1. BIP-39 `PBKDF2-HMAC-SHA512` is executed for 2,048 iterations with salt `mnemonic` + `passphrase` to derive a 512-bit intermediate seed.
> 2. **HKDF-SHA-256** (RFC 5869) is applied to the 512-bit seed for cryptographic domain separation to derive independent sub-keys:
>    $$\text{PRK} = \text{HKDF-Extract}(\text{Salt} = \text{"HealthVault-Master-Salt-v1"}, \text{IKM} = \text{Seed}_{512})$$
>    $$K_{\text{recovery}} = \text{HKDF-Expand}(\text{PRK}, \text{Info} = \text{"healthvault-mvik-backup-aes256-gcm"}, L = 32)$$
>    $$K_{\text{auth}} = \text{HKDF-Expand}(\text{PRK}, \text{Info} = \text{"healthvault-mvik-auth-token"}, L = 32)$$
3. **Classification**: `[Confirmed Standard: RFC 5869 / BIP-39]`

### 4.3 Backup Envelope Schema
The encrypted backup envelope uploaded to `public.patient_key_backups` conforms to:
```json
{
  "version": 1,
  "key_fingerprint": "a3f5b7c9e1... (SHA-256 of PK_patient)",
  "kdf_spec": {
    "standard": "BIP-39 / RFC 5869",
    "kdf": "PBKDF2-HMAC-SHA512 + HKDF-SHA256",
    "iterations": 2048,
    "salt_string": "mnemonic",
    "has_passphrase": false
  },
  "nonce_base64": "vB8xPz... (12 bytes)",
  "aad_base64": "eyJhYWQiOi... (Canonical JSON metadata)",
  "ciphertext_base64": "kL90Wq... (Encrypted PKCS#8 SK_patient + 16-byte GCM Tag)"
}
```

---

## 5. DOCUMENT ENCRYPTION PROTOCOL

### 5.1 Data Encryption Key (DEK) Generation
For every individual medical record uploaded:
1. Exactly 32 bytes (256 bits) of random entropy are generated:
   $$\text{DEK} \leftarrow \text{SecureRandom.nextBytes}(32)$$
2. Each DEK is unique to that specific record and is never reused across documents.
3. **Classification**: `[Confirmed Standard: NIST SP 800-133 Rev. 2]`

### 5.2 Content & Metadata Encryption Algorithm
- **Algorithm**: `AES-256-GCM` (`NIST SP 800-38D`).
- **Cipher Key**: $DEK$ (256 bits).
- **Nonce (Initialization Vector)**: Exactly 12 bytes (96 bits) generated independently via CSPRNG for every encryption invocation:
  $$\text{Nonce} \leftarrow \text{SecureRandom.nextBytes}(12)$$
- **Authentication Tag**: Exactly 128 bits (16 bytes).
- **Associated Authenticated Data (AAD)**:
  To prevent cross-record substitution, ciphertext tampering, or swapping record categories in the database, the AAD binds structural parameters:
  $$\text{AAD} = \text{CanonicalJSON}(\{ \text{"version"}: 1, \text{"file\_id"}: \text{fileId}, \text{"patient\_id"}: \text{patientId}, \text{"file\_category"}: \text{category}, \text{"plaintext\_sha256"}: \text{sha256} \})$$
  If a malicious actor alters `file_category` or `patient_id` in the database, the GCM authentication tag verification fails during decryption.
- **Classification**: `[Confirmed Standard: NIST SP 800-38D / RFC 5116]`

### 5.3 Sensitive Clinical Metadata Protection (Zero Plaintext PHI)
All clinical metadata fields are encapsulated into an **Encrypted Clinical Metadata Package (ECMP)**:
$$\text{ECMP} = \{ \text{title}, \text{ocr\_text}, \text{ai\_summary}, \text{diagnosis}, \text{medicines}, \text{hospital\_name}, \text{doctor\_name}, \text{tags}, \text{notes} \}$$
The serialized UTF-8 bytes of this JSON structure are encrypted under the document's $DEK$ with a dedicated random 12-byte nonce, producing:
- `encrypted_metadata_blob`
- `metadata_nonce`
- `metadata_auth_tag`
- **Classification**: `[Recommended Design Decision]`

### 5.4 Chunked Encryption for Large Clinical Files (> 5MB)
Medical imaging scans (DICOM, CT, MRI, high-resolution ultrasounds) can exceed 20MB–50MB. Performing atomic in-memory AES-GCM causes Android Out-Of-Memory (OOM) crashes.
- **Specification**: **Stream/Chunked AEAD** (based on Google Tink / RFC 5116 concepts).
- The file is partitioned into fixed 1MB chunks:
  $$\text{Chunk}_0, \text{Chunk}_1, \dots, \text{Chunk}_{k-1}$$
- For chunk $i \in [0, k-1]$:
  $$\text{Nonce}_i = \text{BaseNonce}_{8\text{ bytes}} \parallel \text{BigEndianUInt32}(i)$$
  $$\text{AAD}_i = \text{AAD}_{\text{doc}} \parallel \text{BigEndianUInt32}(i) \parallel (\text{is\_final\_chunk ? 0x01 : 0x00})$$
  $$\text{CipherChunk}_i = \text{AES-GCM-Encrypt}(DEK, \text{Nonce}_i, \text{Chunk}_i, \text{AAD}_i)$$
- Appending the final chunk indicator into $\text{AAD}$ mathematically prevents chunk truncation, re-ordering, or splicing attacks.
- **Classification**: `[Confirmed Standard: Google Tink Streaming AEAD / IETF RFC 5116]`

---

## 6. DOCTOR KEY-SHARING PROTOCOL

### 6.1 Cryptographic Protocol Comparison

| Protocol Option | Mathematical Primitive | Android (Kotlin) Support | Web Browser (Web Crypto) Support | Security & Performance | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HPKE (RFC 9180)** | `DHKEM(P-256, HKDF-256)` + `AES-256-GCM` | Supported via Google Tink or Bouncy Castle. | Requires external JS library (`@hpke/core`). Native browser API in progress. | State-of-the-art formal security proof; modern standard. | Recommended for Phase 2 / future. |
| **ECDH (NIST P-256) + HKDF + AES-GCM** | `secp256r1` ECDH + RFC 5869 HKDF + AES-256-GCM | **100% Native** in Android JCA (`java.security`). | **100% Native** in W3C Web Crypto (`crypto.subtle`). | Mature, battle-tested; identical cross-platform support with **zero external libraries**. | **RECOMMENDED STANDARD** |
| **X25519 + ChaCha20-Poly1305** | Curve25519 + ChaCha20 | Native in Android 13+; older requires BouncyCastle. | Subsampling in WebCrypto (Safari/Chrome recent only). | Excellent speed and resistance to side-channels, but browser support is fragmented on older devices. | Deferred. |
| **RSA-OAEP (4096-bit)** | Factoring / RSA | Native in Android JCA. | Native in WebCrypto. | Heavy computational overhead, massive ciphertext expansion, vulnerable to timing issues if unpadded. | Rejected. |

### 6.2 Recommended Standard: Ephemeral-Static P-256 ECDH Key Agreement
Health Vault implements Ephemeral-Static ECDH over curve NIST P-256 (`secp256r1`).

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient (Android Client)
    participant Cloud as Supabase (PostgreSQL + RLS)
    actor Doctor as Doctor (React Web Portal)

    Note over Doctor: 1. Doctor Onboarding
    Doctor->>Doctor: Generate P-256 Keypair (SK_doc, PK_doc) via crypto.subtle
    Doctor->>Cloud: Publish PK_doc to public.doctors (Admin verifies license)

    Note over Doctor,Patient: 2. Request Phase
    Doctor->>Cloud: Request Access (patient_id, reason="Cardiology Consult", duration=30m)
    Cloud->>Patient: Realtime WebSocket Alert (Incoming Doctor Request)

    Note over Patient: 3. Cryptographic Approval Handshake
    Patient->>Patient: Decrypt Document DEK using SK_patient
    Patient->>Patient: Generate Ephemeral P-256 Keypair (eSK_pat, ePK_pat)
    Patient->>Patient: Compute Shared Secret Z = ECDH(eSK_pat, PK_doc)
    Patient->>Patient: Derive KWK = HKDF-SHA256(IKM=Z, Salt=RequestID, Info="HealthVault-Doctor-DEK-Wrap", L=32)
    Patient->>Patient: Wrapped_DEK = AES-256-GCM(KWK, Nonce_wrap, DEK, AAD={RecordID, DoctorID, Expiry})
    Patient->>Cloud: Insert record_access_keys(record_id, recipient=doctor_id, ePK_pat, Nonce_wrap, Wrapped_DEK, Expiry)
    Patient->>Cloud: Update doctor_access_requests status = 'APPROVED'

    Note over Doctor: 4. In-Browser Decryption
    Doctor->>Cloud: Query record_access_keys & storage.objects
    Note over Cloud: PostgreSQL RLS confirms: Expiry > NOW()
    Cloud->>Doctor: Return Encrypted Blob + { ePK_pat, Nonce_wrap, Wrapped_DEK }
    Doctor->>Doctor: Compute Shared Secret Z = ECDH(SK_doc, ePK_pat)
    Doctor->>Doctor: Derive KWK = HKDF-SHA256(IKM=Z, Salt=RequestID, Info="HealthVault-Doctor-DEK-Wrap", L=32)
    Doctor->>Doctor: DEK = AES-256-GCM-Decrypt(KWK, Nonce_wrap, Wrapped_DEK, AAD)
    Doctor->>Doctor: Document = AES-256-GCM-Decrypt(DEK, Doc_Nonce, Encrypted_Blob, Doc_AAD)
    Doctor->>Cloud: Log Audit Event ("DECRYPTED_RECORD_VIEWED")
```

### 6.3 Public Key Authentication & MITM Prevention
To prevent an attacker from substituting their own public key for the doctor’s public key:
1. **Admin Cryptographic Certification**: When an administrator verifies a doctor’s medical license, an administrative digital signature (`ECDSA-P256-SHA256`) is computed over `(doctor_id || doctor_license || PK_doc)`.
2. **Signature Verification**: The patient's Android client downloads the doctor’s public key along with the admin signature and verifies the signature using the hardcoded Admin Root Verification Public Key before performing ECDH key wrapping.
3. This completely neutralizes backend database tampering or public-key substitution attacks.
4. **Classification**: `[Recommended Design Decision]`

---

## 7. CROSS-DEVICE & CROSS-PLATFORM COMPATIBILITY

To ensure flawless interoperability between Android Kotlin and Browser Web Crypto, the exact serialization formats are standardized below.

### 7.1 Binary & Key Serialization Standards

| Component | Standard Format | Byte Representation | String Encoding | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Public Key** | X.509 `SubjectPublicKeyInfo` (SPKI) | ANSI X9.63 uncompressed point (`0x04 \|\| X \|\| Y`) | Base64 (Standard RFC 4648) | Supported natively by `KeyFactory.generatePublic()` (Android) and `crypto.subtle.importKey("spki")` (Browser). |
| **Private Key** | PKCS#8 `PrivateKeyInfo` | ASN.1 DER encoded | Base64 (Standard RFC 4648) | Supported natively by `KeyFactory.generatePrivate()` (Android) and `crypto.subtle.importKey("pkcs8")` (Browser). |
| **Symmetric DEK** | Raw Key Bytes | Exactly 32 bytes (`0x00`–`0xFF`) | Base64 (Standard RFC 4648) | Exported only in memory; imported via `SecretKeySpec` (Android) and `importKey("raw")` (Browser). |
| **AEAD Nonce** | Raw Bytes | Exactly 12 bytes (96 bits) | Base64 (Standard RFC 4648) | Passed as `GCMParameterSpec` (Android) and `iv: Uint8Array` (Browser). |
| **AEAD Tag** | Raw Bytes | Exactly 16 bytes (128 bits) | Appended to ciphertext | **Android JCA / Web Crypto Alignment**: Web Crypto automatically appends the 16-byte tag to the ciphertext on encrypt, and expects it at the end on decrypt. Android JCA's `Cipher.doFinal()` does the exact same thing. Both platforms produce and consume identical byte arrays. |
| **AAD Format** | RFC 8785 JSON Canonicalization (JCS) | UTF-8 encoded bytes | UTF-8 string | Strict sorted keys, no whitespace, ensuring identical binary AAD on Android and TypeScript. |

---

## 8. REVOCATION AND KEY ROTATION

### 8.1 Granular Revocation Scenarios

```mermaid
flowchart TD
    REVOKE_ACTION["Revocation Triggered"] --> TYPE{Revocation Type}

    TYPE -->|1. Patient Revokes Doctor Access| ACT1["Delete Wrapped DEK from record_access_keys\nSet doctor_access_requests.status = 'REVOKED'\nRLS immediately blocks storage and key fetch"]
    TYPE -->|2. Doctor Account Suspended| ACT2["Set doctors.is_verified = false\nRevoke all active sessions via Supabase Auth Admin API\nRLS blocks all queries across all patients"]
    TYPE -->|3. Doctor Key Compromised| ACT3["Doctor generates new P-256 Keypair\nAdmin re-certifies new PK_doc\nAll historical granted envelopes expired"]
    TYPE -->|4. Patient Stolen Phone| ACT4["Patient uses Recovery Phrase on new device\nOld Android Keystore KEK is inaccessible to thief\nPatient rotates MVIK, re-wraps DEKs on new device"]
    TYPE -->|5. Compromised Recovery Phrase| ACT5["Download all DEKs using current device\nGenerate new 24-word phrase\nRe-encrypt MVIK with new recovery key\nDelete old backup envelope from cloud"]
    TYPE -->|6. Compromised Document DEK| ACT6["Decrypt document\nGenerate fresh random DEK\nRe-encrypt document & metadata with new DEK\nOverwrite storage blob\nRe-wrap new DEK for patient and active doctors"]
```

### 8.2 The "Already-Downloaded Plaintext" Reality
> [!WARNING]
> **Fundamental Cryptographic Limitation**:
> Revoking access terminates all **future** retrieval: the doctor can no longer download the storage blob, query the key, or obtain new decryption tokens. However, **cryptography cannot remotely delete bits already decrypted in browser memory or saved as a local PDF/printout by a doctor prior to revocation.**
> This limitation is mathematically absolute in zero-knowledge architectures. Mitigation relies on legal audit logs, doctor accountability agreements, and ephemeral browser memory lifecycles (no persistent caching in IndexedDB/LocalStorage).

---

## 9. KEY BACKUP AND DISASTER RECOVERY MATRIX

| Disaster Scenario | Cryptographic State | Recovery Procedure | Outcome |
| :--- | :--- | :--- | :--- |
| **1. Lost / Destroyed Android Phone** (User has 24-word phrase) | Device hardware KEK lost. Cloud holds encrypted $SK_{\text{patient}}$ backup and encrypted DEKs. | 1. Install app on new Android phone.<br>2. Enter 24-word recovery phrase.<br>3. Derive $K_{\text{recovery}}$ via BIP-39/HKDF.<br>4. Download backup envelope from Supabase.<br>5. Decrypt $SK_{\text{patient}}$.<br>6. Generate fresh hardware KEK in new phone's Keystore to protect $SK_{\text{patient}}$. | **100% Data Recovered**. Zero admin intervention required. |
| **2. Reinstalled App / Cleared App Data** | Local Keystore keys wiped. Cloud backup intact. | Same as Scenario 1. | **100% Data Recovered**. |
| **3. Forgotten Supabase Account Password** | Auth credentials lost. Vault keys intact on device or recovery phrase. | 1. Reset password via Supabase Auth email OTP.<br>2. Authenticate to Supabase.<br>3. Restore vault using local KeyStore key or recovery phrase. | **100% Data Recovered**. Password does not encrypt health records. |
| **4. Forgotten Recovery Phrase** (Patient still has active Android phone) | Cloud backup unrecoverable. Active phone holds decrypted $SK_{\text{patient}}$ protected by Keystore. | 1. Unlock app using Biometric / PIN.<br>2. Navigate to "Security & Recovery Settings".<br>3. Generate a brand new 24-word recovery phrase.<br>4. Re-derive new $K_{\text{recovery}}$ and upload new backup envelope.<br>5. Delete old backup envelope. | **100% Data Recovered & Secured**. |
| **5. Lost Recovery Phrase AND Lost All Devices** | No copies of $SK_{\text{patient}}$ or recovery seed exist anywhere in the universe. | **NO RECOVERY POSSIBLE**. Backend holds only ciphertext. Without the private key or recovery seed, decryption is mathematically impossible. | **PERMANENT DATA LOSS** (Strict consequence of genuine Zero-Knowledge architecture). |
| **6. Compromised Recovery Phrase** (Attacker saw recovery sheet) | Attacker can derive $K_{\text{recovery}}$ and decrypt cloud backup. | 1. Immediate action on authorized phone.<br>2. Generate new MVIK keypair and new recovery phrase.<br>3. Re-encrypt all DEKs under new public key.<br>4. Overwrite cloud backup envelope. | **Recoverable if executed before attacker accesses cloud account.** |
| **7. Corrupted Backup Envelope** | Supabase database blob corrupted. | If patient still has active phone, re-upload backup. If active phone is also lost, data is unrecoverable. | Prevented via multi-region storage backups and cryptographic checksums. |
| **8. Complete Backend Outage / Supabase Paused** | Cloud offline. | Patient can view all locally cached records in Room database (protected by SQLCipher + Keystore KEK) completely offline. | **100% Offline Access Maintained**. |

---

## 10. THREAT MODEL & SECURITY EVALUATION

| Threat Vector | Attack Mechanism | Architectural Defense | Residual Risk / Limitations |
| :--- | :--- | :--- | :--- |
| **1. Rogue Cloud Administrator / Subpoena** | Supabase admin queries database tables and storage buckets directly. | All document payloads, metadata (diagnoses, meds, OCR), and private keys are encrypted with AES-256-GCM. Admin sees only random ciphertext bytes and public keys. | Traffic metadata (upload timestamps, file sizes, doctor request frequencies) remains visible unless padded. |
| **2. SQL Injection / Database Breach** | Attacker dumps entire PostgreSQL database. | Attackers obtain ciphertext, public keys, and blinded audit logs. No plaintext PHI or private keys exist in the database. | Same as Threat 1. Attacker must break AES-256 or curve P-256 to decrypt. |
| **3. Malicious / Impersonated Doctor** | Rogue actor registers as a doctor to harvest patient data. | 1. Doctor cannot query records without explicit patient approval.<br>2. Admin must verify medical license before public key is certified.<br>3. RLS blocks storage access. | Rogue verified doctor could theoretically misuse records explicitly granted to them by a patient. |
| **4. Public-Key Substitution (MITM)** | Malicious backend replaces Doctor's public key with attacker's public key during sharing handshake. | Doctor public key is cryptographically signed by the Admin Medical Registry Key. Android client verifies signature before wrapping DEK. | Compromise of Admin Root Signing Key would enable key substitution. |
| **5. AES-GCM Nonce Reuse** | Encrypting two different plaintexts with the same key and nonce leaks the XOR of plaintexts and allows tag forgery. | 1. Every document has an independent, unique DEK.<br>2. Every encryption operation generates a fresh 96-bit CSPRNG nonce.<br>3. With independent DEKs, cross-document nonce collision is cryptographically harmless. | Defective CSPRNG on client device. Mitigated by testing entropy sources. |
| **6. Patient Device Theft** | Thief steals physical Android phone. | Phone is locked with biometric/PIN. Keystore KEK enforces `setUserAuthenticationRequired(true)`. App database is encrypted via SQLCipher. | Device-level zero-day exploits or coerced physical biometric unlock. |
| **7. Malicious Browser Extension / XSS on Doctor Portal** | Attacker injects script into Doctor's browser while viewing records. | Document is decrypted in browser memory. Attacker with DOM/memory execution access can scrape decrypted DOM elements. | Browser XSS bypasses client-side crypto. Mitigated by strict Content Security Policy (CSP), subresource integrity, and no third-party scripts. |
| **8. Replay Attacks on Doctor Access** | Attacker intercepts an old wrapped DEK and attempts to reuse it after session expiry. | 1. Nonce and AAD include expiry timestamp.<br>2. PostgreSQL RLS rejects queries where `NOW() > session_expiry`. | Client clock skew. Mitigated by enforcing server-side time in RLS. |

---

## 11. CRYPTOGRAPHIC TEST SPECIFICATION

To ensure verifiable correctness before deploying code, the implementation must pass the following test matrix:

### 11.1 Standard Cryptographic Test Vectors

#### A. HKDF-SHA-256 (RFC 5869 Test Vector 1)
```
IKM  = 0x0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b0b (22 octets)
Salt = 0x000102030405060708090a0b0c (13 octets)
Info = 0xf0f1f2f3f4f5f6f7f8f9 (10 octets)
L    = 42 octets
Expected PRK = 0x077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e0
Expected OKM = 0x3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865
```

#### B. AES-256-GCM (NIST SP 800-38D / CAVP Test Case)
```
Key:   0000000000000000000000000000000000000000000000000000000000000000
IV:    000000000000000000000000
PT:    (Empty string)
AAD:   (Empty string)
CT:    (Empty string)
Tag:   530f8afbc74536b9a963b4f1c4cb738b
```

#### C. BIP-39 Official Test Vector (256-bit Entropy)
```
Entropy:  7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
Mnemonic: legal winner thank year wave sausage worth useful legal winner thank year wave sausage worth useful legal winner thank year wave sausage worth title
Passphrase: "TREZOR"
Seed (512-bit): 4e4c23d70e80b2c124df0ba4ef6e80b4317f2bc2922129d20c7493caeb21be0b798fca2066c07542d137b864a782488a0ec4764b8ee7bc9ab43bc6f3df1a12e2
```

### 11.2 Negative & Mutation Test Requirements
1. **Tag Tampering**: Alter a single bit in the 16-byte authentication tag $\rightarrow$ Decryption must throw `AEADBadTagException` (Android) or `OperationError` (WebCrypto).
2. **Ciphertext Bit-Flipping**: Alter a single byte of encrypted document payload $\rightarrow$ Decryption must fail with zero plaintext leaked.
3. **AAD Mismatch**: Encrypt with `file_category: "Blood Tests"`, attempt decryption with `file_category: "Surgeries"` $\rightarrow$ Decryption must fail immediately.
4. **Truncated Nonce**: Supply an 11-byte nonce $\rightarrow$ Must throw invalid parameter exception.
5. **Cross-Platform Compatibility Roundtrip**:
   - Generate keypair and encrypt document on Android unit test.
   - Decrypt the exact same ciphertext, nonce, and tag in a Node.js / headless Chrome Web Crypto test environment.
   - Verify decrypted bytes match original byte-for-byte.

---

## 12. LIBRARY AND DEPENDENCY RECOMMENDATIONS

To satisfy the **$0.00/month constraint** and avoid unmaintained third-party cryptographic code:

### 12.1 Android Dependencies

| Library | Package Identifier | Purpose | License | Maintenance & Security Status | Cost |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Java Cryptography Architecture (JCA)** | `java.security.*`, `javax.crypto.*` | P-256 ECDH, AES-256-GCM, SecureRandom | Built-in | Maintained by Google / Android OS | $0.00 |
| **Android Keystore Provider** | `android.security.keystore.*` | Hardware-backed KEK storage, biometric gating | Built-in | Maintained by Google / Android OS | $0.00 |
| **Google Tink (Android)** | `com.google.crypto.tink:tink-android:1.15.0` | Misuse-resistant streaming AEAD for large scans | Apache 2.0 | Actively maintained by Google Security | $0.00 |
| **SQLCipher for Android** | `net.zetetic:android-database-sqlcipher:4.5.4` | Full 256-bit AES encryption of Room database | BSD | Industry standard, community edition | $0.00 |
| **Google ML Kit Text Recognition** | `com.google.android.gms:play-services-mlkit-text-recognition:19.0.1` | 100% on-device local OCR processing | Proprietary Free | Maintained by Google, zero network calls | $0.00 |

### 12.2 Web Browser Dependencies

| Library | Package Identifier | Purpose | License | Maintenance & Security Status | Cost |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **W3C Web Crypto API** | `window.crypto.subtle` | Native P-256 ECDH, HKDF, AES-256-GCM in browser | Built-in | W3C Standard, built into all modern browsers | $0.00 |
| **BIP-39 TypeScript Utility** | `@scure/bip39:1.4.0` | Audited, zero-dependency BIP-39 mnemonic engine | MIT | Actively maintained by Paul Miller (Scure) | $0.00 |

---

## 13. KNOWN LIMITATIONS

1. **Client Endpoint Compromise**: If an attacker installs a kernel-level keylogger or screen-scraper on the patient's phone or doctor's PC, keys or plaintext displayed on screen can be intercepted. Zero-knowledge cryptography protects data in transit and at rest, not compromised display hardware.
2. **Metadata Traffic Analysis**: While document content and diagnoses are 100% encrypted, backend operators can observe packet timings and storage blob file sizes (e.g., an 80MB file is likely an MRI, while a 200KB file is a lab report).
3. **No Revocation of Previously Decrypted Files**: As documented in Section 8.2, a doctor who viewed a record during an approved session could have taken a screenshot or printed the record. Revocation applies strictly to future decryption attempts.
4. **BIP-39 Passphrase Loss**: If a patient chooses to configure an optional 25th word (passphrase) and forgets it, the recovery phrase cannot decrypt the vault backup.

---

## 14. UNRESOLVED DESIGN DECISIONS

The following architectural choices require stakeholder alignment before production implementation:

1. **Mnemonic Passphrase Support (BIP-39 25th Word)**:
   - *Option A (Recommended)*: Disable the optional 25th word in the mobile UI to eliminate the risk of accidental permanent data loss by non-technical patients.
   - *Option B*: Provide an "Advanced Security" toggle permitting the 25th word with explicit warnings.
2. **Document Padding for Size Obfuscation**:
   - *Option A*: Apply fixed-size block padding (e.g., pad all documents to multiples of 512KB) before encryption to mask document types from cloud traffic analysis.
   - *Option B (Recommended for Free Tier)*: Upload raw encrypted length without padding to minimize storage consumption against the Supabase 1GB free storage limit.
3. **Doctor Portal Session Key Storage**:
   - *Option A*: Doctor private key resides strictly in browser memory for the session; doctor must import their private key or passphrase every time they log in.
   - *Option B (Recommended)*: Store doctor private key in browser `IndexedDB`, encrypted with a strong master passphrase via WebCrypto `PBKDF2-AES-GCM`.

---

## 15. IMPLEMENTATION ROADMAP

```mermaid
flowchart LR
    STEP1["Step 1: Cryptographic Engine Module\n(Kotlin & TypeScript Test Suites)"] --> STEP2["Step 2: Recovery Protocol & Keystore Integration\n(BIP-39 & Local KEK)"]
    STEP2 --> STEP3["Step 3: Document AEAD & Metadata Encryption\n(DEK Lifecycle)"]
    STEP3 --> STEP4["Step 4: Asymmetric Doctor Sharing Engine\n(ECDH P-256 + WebCrypto)"]
    STEP4 --> STEP5["Step 5: Database Schema & RLS Enforcement\n(Supabase Integration)"]
```

1. **Step 1: Core Cryptographic Primitives**: Implement isolated, pure unit-testable cryptographic modules in Kotlin and TypeScript. Validate against standard test vectors (HKDF, AES-GCM, BIP-39).
2. **Step 2: Key Derivation & Recovery Module**: Implement BIP-39 mnemonic generation, seed derivation, and Keystore hardware binding on Android.
3. **Step 3: Document Pipeline Migration**: Replace mock text encryption in `CryptoManager.kt` with the unique random DEK + AES-256-GCM + Encrypted Clinical Metadata Package (ECMP) pipeline.
4. **Step 4: Web Crypto Doctor Module**: Implement React Web Crypto keypair generation and ECDH key unwrap routines for the doctor web portal.
5. **Step 5: Cloud Schema & RLS Integration**: Deploy `record_access_keys` and `patient_key_backups` tables with strict Row Level Security policies.

---
*End of Architectural Specification. This document is submitted for engineering review prior to code implementation.*
