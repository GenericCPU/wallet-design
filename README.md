# Multi-Chain Wallet Cryptographic Design

A technical design note explaining why a modern multi-chain wallet should build its core custody, private payment receiving, and internal encrypted transport on **open, broadly scrutinized pre-2016 cryptographic standards** rather than extending ecosystem-specific or double-derived static key schemes across multiple blockchains and clean-room implementations.

## Architecture at a Glance

| Layer | Design Choice | Standard / Lineage | Rationale |
|---|---|---|---|
| **Own Receive & Change Keys (UTXO & EVM)** | BIP-32 / BIP-39 / BIP-44 / BIP-84 | 2012-2017 open BIPs | Mainstream wallet interoperability, receive/change address rotation, zero vendor lock-in |
| **Solana Ed25519 Keys** | SLIP-0010 (hardened Ed25519) | 2016 open SLIP | Matches mainstream Solana wallets (`m/44'/501'/account'/index'`) |
| **Private Offline UTXO Payments** | Ephemeral Stealth Addresses + encrypted off-chain notice | 2013/2014 CryptoNote / Peter Todd stealth | Unlinkable one-time P2WPKH/P2PKH outputs, zero on-chain `OP_RETURN` bloat, works offline |
| **Account-Based Payments (EVM / Solana)** | Fresh or requested BIP-44 / SLIP-0010 addresses | BIP-44 / SLIP-0010 | Avoids stranding tokens on gasless/rentless stealth accounts |
| **Internal Sealing & Peer Sync** | Ephemeral-static X25519 + HKDF-SHA-256 + AES-256-GCM (`HCX1` / `HDP2`) | RFC 7748, RFC 5869, NIST SP 800-38D | Forward secrecy per message, fewer curve ops, constant-time ladder, low-order rejection |
| **External Protocol Adapters & Legacy Funds** | Isolated compatibility boundary + read-only sweep paths | Protocol-specific | Preserves backward compatibility without leaking legacy schemes into core custody or transport |

---

## Why This Architecture?

### 1. Why We Avoid Double-Derived Static Symmetric Keys (`V2C * P2S`)

Some wallet protocols derive per-context symmetric keys between two long-term identity keypairs `(V1C, P1C)` and `(V1S, P1S)` by:

1. Computing a static ECDH shared secret: `S = V1C * P1S`
2. Computing a context tweak: `t = HMAC-SHA256(S, context)`
3. Deriving a second keypair on both sides: `V2C = V1C + t` and `P2S = P1S + t * G`
4. Multiplying the two derived keys together: `CS = V2C * P2S`

From a purely cryptographic engineering standpoint, steps 3-4 are **redundant and weaker than standard KDF and ephemeral-static constructions**:

- **Redundant elliptic-curve work:** Both sides already computed `S = V1C * P1S` in step 1. Passing `(S, context)` into **RFC 5869 HKDF-SHA-256** yields an isolated, domain-separated 256-bit symmetric key (which can still be shared per context for auditing) without performing extra scalar-point multiplications (`t * G` and `V2C * P2S`).
- **No forward secrecy:** Because `V2C` and `P2S` are deterministic functions of two static identity keys, compromising either root key exposes every historical ciphertext encrypted under `CS`. Ephemeral-static **X25519** (`HCX1`) generates a fresh random keypair per envelope, giving forward secrecy out of the box.
- **Not needed for private payments either:** The genuinely useful property of non-interactive private receiving—letting a sender derive a fresh, unlinkable on-chain address while the receiver is offline—is already solved cleanly by **2013/2014 ephemeral stealth addresses** (`P = B + H(domain || r * S) * G`). Ephemeral stealth uses a throwaway random scalar `r` per payment, so payments are never cryptographically tied to a sender's static master key.

### 2. Clean-Room & Open-Standards Hygiene

When a wallet ships native clean-room implementations across multiple runtimes (for example Rust desktop, native mobile, and multi-chain TypeScript), extending single-ecosystem key-derivation schemes into core custody and internal transport creates unnecessary coupling:

- **Clean-room rewrites stand on their own.** Code-specific license or non-assertion covenants attached to a third-party reference SDK generally apply only to that specific codebase or works derived from it—not to independent clean-room implementations in another language or to usage on other blockchains.
- **Pre-2016 open standards remove ambiguity.** Building multi-chain custody, offline private receiving, and internal encryption on universally implemented IETF, BIP, and SLIP standards (BIP-32, BIP-39, BIP-44, BIP-84, SLIP-0010, CryptoNote/Todd ephemeral stealth, RFC 7748 X25519, RFC 5869 HKDF-SHA-256, AES-256-GCM) brings decades of public cryptanalysis, straightforward external security audits, and zero dependency on vendor-controlled covenants.
- **Strict boundary isolation.** Any protocol-specific derivation required for external ecosystem interoperability stays fenced strictly behind an explicit external adapter—and existing user balances on legacy schemes stay recoverable through read-only sweep paths—never leaking into new multi-chain addresses or internal sync.

---

## Architecture Overview

```mermaid
flowchart TD
    Seed["Master Seed (BIP-39 or Account Root)"]

    subgraph Core["Core Open-Standards Layer (Default for All New State)"]
        HD["Standard HD Keys - BIP-44 / BIP-84 / SLIP-0010"]
        Stealth["Ephemeral Stealth Addresses - Offline Private UTXO Receiving"]
        Seal["Internal Transport & Sync - X25519 + HKDF-SHA-256 + AES-256-GCM"]
    end

    subgraph Fence["Fenced Compatibility Layer"]
        Ext["External Protocol Adapters (Scoped to Third-Party Specs)"]
        Legacy["Read-Only Legacy Sweep (Recover Existing Funds Only)"]
    end

    Seed --> HD
    Seed --> Stealth
    Seed --> Seal
    Seed -.-> Ext
    Seed -.-> Legacy
```

---

## Specification Documents

- **[Multi-Chain HD Key Derivation (`docs/key-derivation.md`)](./docs/key-derivation.md)** — Exact BIP-44, BIP-84, and SLIP-0010 derivation paths, seed construction, mainstream wallet interoperability, and read-only legacy sweep migration.
- **[Private Payments & Ephemeral Stealth (`docs/private-payments.md`)](./docs/private-payments.md)** — Offline unlinkable UTXO payments via 2013/2014 ephemeral stealth addresses over an encrypted notice channel, plus why EVM and Solana use fresh BIP-44/SLIP-0010 addresses instead.
- **[Internal Sealing & Peer Sync (`docs/internal-encryption.md`)](./docs/internal-encryption.md)** — Reference wire formats for `HCX1` (ephemeral-static X25519 + HKDF-SHA-256 + AES-256-GCM) and `HDP2` (HKDF-bound LAN peer authentication and sealing), security guarantees, and safe rollout.

## License

Licensed under the [Apache License, Version 2.0](./LICENSE).
