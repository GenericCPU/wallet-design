# Private Handle Payments & Ephemeral Stealth Addresses

Human-readable handles (`$alice`, `alice@example.com`) simplify payments, but publishing a single static address destroys on-chain privacy. Conversely, deriving payment addresses from a **sender's static master identity key** unnecessarily couples payments to sender identity and introduces non-standard derivation protocols.

This design splits private payments cleanly by blockchain accounting model:

1. **UTXO chains (BTC, LTC, BCH, DOGE):** **Ephemeral Stealth Addresses** (2013/2014 CryptoNote / Peter Todd stealth design) paired with an encrypted off-chain payment notice.
2. **Account-based chains (EVM / USDC, Solana):** **Fresh or requested BIP-44 / SLIP-0010 addresses** (live request or single-use receiver-signed pool).

---

## 1. Ephemeral Stealth Addresses for UTXO Chains

### Receiver Setup (Meta-Address)

From the standard 64-byte HD seed, the receiver derives a dedicated hardened stealth branch per UTXO coin and account (`change = 2'`):

- **Scan private key `s`:** `m/purpose'/coin'/account'/2'/0'` -> scan public key `S = s * G` (33-byte compressed secp256k1)
- **Spend private key `b`:** `m/purpose'/coin'/account'/2'/1'` -> spend public key `B = b * G` (33-byte compressed secp256k1)

The receiver publishes only the public meta-address `(S, B)` on their handle profile. Separating `s` and `b` allows a watch-only device or scanner holding `(s, B)` to detect incoming payments without holding spend authority `b`.

### Sender Flow (Works Offline)

To pay `(S, B)` without interacting with the receiver:

1. Sample a fresh, cryptographically random ephemeral scalar `r` (`1 <= r < n`) for this payment only.
2. Compute the ephemeral public key `R = r * G` (33-byte compressed).
3. Compute the ECDH point `Q = r * S` and encode it in 33-byte compressed SEC1 form (`compress(Q)`).
4. Compute the domain-separated scalar tweak:
   ```text
   tweak = SHA-256("handcash-ephemeral-stealth-v1:" || compress(r * S)) mod n
   ```
   Fail closed if `tweak == 0` or `Q` is the point at infinity.
5. Compute the fresh one-time output public key:
   ```text
   P = B + tweak * G
   ```
6. Lock funds to `P` using the chain's standard output script (native SegWit P2WPKH on BTC/LTC; P2PKH on BCH/DOGE).
7. Deliver `R` (and payment metadata) inside the wallet's existing **encrypted off-chain payment notice**.

### Receiver Recovery

Upon receiving the notice containing `R` (and optionally the expected `P`):

1. Validate `R` is a valid compressed secp256k1 point.
2. Compute `Q = s * R` and `tweak = SHA-256("handcash-ephemeral-stealth-v1:" || compress(s * R)) mod n`.
3. Recover the one-time spending private key:
   ```text
   p = (b + tweak) mod n
   ```
4. **Fail-closed verification:** Reject if `p == 0`, and when the expected output public key `P` is present, verify `p * G == P` before accepting or signing.

### Why Off-Chain `R` Delivery Matters

Classic on-chain stealth protocols embed the 33-byte ephemeral public key `R` in an `OP_RETURN` output, adding transaction bytes, fees, and a visible on-chain fingerprint. Delivering `R` inside the existing encrypted payment notice produces **indistinguishable standard P2WPKH / P2PKH outputs on-chain** with zero `OP_RETURN` bloat—while still working completely offline.

---

## 2. Why Account-Based Chains (EVM / Solana) Do Not Use Stealth Addresses

On UTXO chains, spending a stealth output requires only a signature from `p`—the output pays its own network fee. On account-based chains (EVM ERC-20/USDC, Solana SPL tokens):

- Sending USDC or an SPL token to a brand-new stealth address strands the tokens until that address is also funded with native gas (ETH/ARC) or SOL rent/fees.
- Funding gas from a main account links the stealth address back to the user unless separate relayer or paymaster infrastructure is operated.

Therefore, EVM/USDC and Solana use **fresh BIP-44 (`m/44'/60'/account'/0/i`) and SLIP-0010 (`m/44'/501'/account'/i'`) addresses**—either requested live from the receiver over encrypted messaging or drawn once from a small receiver-signed address pool when offline.

---

## 3. Approach Comparison

| Property | Ephemeral Stealth + Encrypted Notice | One-Time BIP-44/84 Address Pool | Static Counterparty Derivation |
|---|---|---|---|
| **Works when receiver is offline** | Yes | Yes (until pool depletes) | Yes |
| **Handle directory can link payments?** | **No** (directory only sees static `(S, B)`) | Partially (directory hands out addresses) | No |
| **On-chain fingerprint** | None (standard P2WPKH / P2PKH) | None (standard addresses) | None |
| **Requires sender's static master key?** | **No** (throwaway random `r`) | **No** | Yes |
| **Watch-only scanning separation** | Yes (`s` scans, `b` spends) | Yes (xpub) | No |
| **Works cleanly for EVM/Solana tokens** | No (gas/rent stranding without relayer) | **Yes** | No (same gas/rent issue) |
| **Cryptographic lineage** | 2013/2014 open prior art | 2012-2014 BIP-32/44 | Ecosystem-specific |
