# Internal Sealing & Device-Peer Sync (`HCX1` & `HDP2`)

Whenever a wallet controls both endpoints—such as vault backups sealed to self, cross-device handover payloads, encrypted payment notices, and LAN device-peer sync—there is no reason to reuse application-layer static identity derivation schemes.

This specification defines two minimal, standards-based constructions built solely on **RFC 7748 X25519**, **RFC 5869 HKDF-SHA-256**, **RFC 2104 HMAC-SHA-256**, and **NIST SP 800-38D AES-256-GCM**.

---

## Why Not Double-Derived Static ECDH (`V2C * P2S`)?

| Property | Double-Derived Static ECDH (`V2C * P2S`) | Ephemeral-Static X25519 + HKDF (`HCX1`) |
|---|---|---|
| **Elliptic-curve operations per message** | 3 (`V1C*P1S`, `tweak*G`, `V2C*P2S`) | 2 on sender (`r*G`, `r*Pub`), 1 on receiver (`sk*R`) |
| **Forward secrecy** | **None** — root key compromise decrypts all historical messages | **Yes** — fresh ephemeral key `eph_secret` per message |
| **Context / domain binding** | Tweak input only | Bound in **both** HKDF `salt`/`info` **and** AES-GCM AAD |
| **Small-subgroup / low-order handling** | Curve-dependent validation | Constant-time Montgomery ladder + explicit all-zero rejection |
| **Standardization & audit pedigree** | Protocol-specific | RFC 7748 + RFC 5869 + AES-256-GCM (TLS 1.3 / Noise / HPKE primitives) |

Even in static-key contexts (such as LAN peer authentication between two devices already sharing an account root key), running **HKDF-SHA-256** directly over the shared secret with explicit salt/nonce and info labels provides clean key separation with **zero elliptic-curve operations**.

---

## 1. `HCX1`: Ephemeral-Static X25519 Sealed Envelope

Used for sealing payloads to another peer's X25519 static public key or sealing vault and handover data to oneself.

### Static Key Derivation from Account Root

```text
x25519_secret = HKDF-SHA-256(salt = None, ikm = account_root_32B, info = "handcash-x25519-identity-v1")
x25519_public = X25519(x25519_secret, basepoint_9)
```

### Sealing (`plaintext`, `recipient_pub`, `context`)

1. Generate 32 random bytes `eph_secret` from the OS CSPRNG and compute `eph_pub = X25519(eph_secret, basepoint_9)`.
2. Compute `shared = X25519(eph_secret, recipient_pub)`. **Fail closed** if `shared` is all zeros (low-order Curve25519 point).
3. Derive the 32-byte AES-256-GCM key:
   ```text
   salt     = eph_pub (32) || recipient_pub (32)
   info     = "handcash-x25519-seal-v1:" || context
   aead_key = HKDF-SHA-256(salt, ikm = shared, info)
   ```
4. Generate a random 12-byte `nonce` from the OS CSPRNG.
5. Construct Associated Authenticated Data (AAD):
   ```text
   aad = "HCX1" || eph_pub (32) || recipient_pub (32) || context
   ```
6. Encrypt `ciphertext || tag (16) = AES-256-GCM-Encrypt(aead_key, nonce, plaintext, aad)`.

### Wire Format

```text
+----------+---------------+------------+--------------------+----------+
| "HCX1"   | eph_pub       | nonce      | ciphertext         | GCM tag  |
| 4 bytes  | 32 bytes      | 12 bytes   | N bytes            | 16 bytes |
+----------+---------------+------------+--------------------+----------+
```

Minimum valid length is `64` bytes (`4 + 32 + 12 + 16`). Opening checks the magic header, rejects all-zero X25519 outputs, reconstructs `aead_key` and `aad` using the recipient's own public key and expected `context`, and fails closed on any authentication mismatch.

---

## 2. `HDP2`: Same-Account LAN Device-Peer Auth & Sealing

Two devices logged into the same account already share the 32-byte `account_root`. Performing elliptic-curve operations to derive a symmetric key between them is unnecessary; HKDF-SHA-256 directly isolates authentication and per-request encryption keys:

### Request Authentication

```text
auth_key = HKDF-SHA-256(salt = None, ikm = account_root_32B, info = "handcash-device-peer-auth-v2")
tag      = HMAC-SHA-256(auth_key, request_data)
```

Verification uses constant-time byte comparison and rejects any tag not equal to 32 bytes.

### Nonce-Bound Payload Sealing

```text
seal_key = HKDF-SHA-256(salt = request_nonce, ikm = account_root_32B, info = "handcash-device-peer-seal-v2")
aad      = "HDP2" || request_nonce
```

Wire format:

```text
+----------+------------+--------------------+----------+
| "HDP2"   | iv         | ciphertext         | GCM tag  |
| 4 bytes  | 12 bytes   | N bytes            | 16 bytes |
+----------+------------+--------------------+----------+
```

Binding `request_nonce` into both the HKDF salt and AES-GCM AAD prevents cross-request replay or ciphertext splicing.

---

## Verification & Rollout Strategy

- **Test vectors:** Constant-time X25519 is validated against official **RFC 7748 Section 5.2** scalar-multiplication vectors and **Section 6.1** Diffie-Hellman Alice/Bob vectors, plus explicit rejection of known low-order points (`0x00..00`, `0x01..00`, etc.).
- **Zeroization:** All secret scalars, derived seeds, shared secrets, and AEAD keys are zeroized on drop.
- **Safe rollout:** During upgrades, peers switch all **outgoing** writes and seals immediately to `HCX1` / `HDP2`, while keeping legacy envelope readers active read-only until older peers have upgraded.
