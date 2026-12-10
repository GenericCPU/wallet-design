# Multi-Chain HD Key Derivation

All core multi-chain receive and change keys use standard, integer-indexed hierarchical deterministic derivation from **BIP-32 (2012)**, **BIP-39 (2013)**, **BIP-44 (2014)**, **BIP-84 (2017)**, and **SLIP-0010 (2016)**. No message-hashed indices, counterparty static key tweaks, or custom elliptic-curve constructions are used for standard wallet custody.

## Derivation Paths

| Asset / Network | Standard | Derivation Path | Address Format |
|---|---|---|---|
| **Bitcoin (BTC)** | BIP-84 | `m/84'/0'/account'/change/index` | Native SegWit P2WPKH (`bc1q...`) |
| **Litecoin (LTC)** | BIP-84 | `m/84'/2'/account'/change/index` | Native SegWit P2WPKH (`ltc1q...`) |
| **Bitcoin Cash (BCH)** | BIP-44 | `m/44'/145'/account'/change/index` | CashAddr P2PKH |
| **Dogecoin (DOGE)** | BIP-44 | `m/44'/3'/account'/change/index` | Mainnet P2PKH |
| **EVM / USDC** | BIP-44 | `m/44'/60'/account'/0/index` | EIP-55 checksummed address |
| **Solana (SOL)** | SLIP-0010 (Ed25519) | `m/44'/501'/account'/index'` | Base58 Ed25519 public key |

### Index Rules

- All secp256k1 paths enforce `account < 2^31`, `change < 2^31`, and `index < 2^31` before applying the hardened bit (`0x8000_0000`) to `purpose'`, `coin_type'`, and `account'`.
- EVM accounts fix `change = 0` (`m/44'/60'/account'/0/index`) to match mainstream Ethereum wallets.
- SLIP-0010 Ed25519 rejects any non-hardened path segment because Ed25519 does not support public child derivation; master derivation computes `HMAC-SHA512("ed25519 seed", seed)` and each child step computes `HMAC-SHA512(chain_code, 0x00 || parent_key || ser32(index | 0x80000000))`.

## Master Seed Construction

1. **BIP-39 Mnemonic Vaults (Default):**
   Use the exact standard 64-byte BIP-39 seed (`PBKDF2-HMAC-SHA512(mnemonic, "mnemonic")`). This guarantees 1:1 seed recovery in mainstream wallets (Sparrow, Electrum, MetaMask, Phantom, hardware signers) without requiring custom recovery tooling.
2. **Isolated Per-Account or Raw-Key Sessions:**
   When only a 32-byte raw root key is in scope (for example, an unlocked single-account session without the vault mnemonic), derive a deterministic 64-byte HD seed using domain-separated `HMAC-SHA512`:
   - Raw-key vault fallback: `HMAC-SHA512("handcash-standard-hd-seed-v1", root_key)`
   - Isolated account root: `HMAC-SHA512("handcash-standard-hd-account-seed-v1", account_root)` (derived with `account = 0`)

## Privacy & Operational Benefits

- **Eliminates static address reuse:** UTXO chains separate external receive (`change = 0`) and internal change (`change = 1`) chains and advance `index` per output, preventing trivial on-chain balance clustering.
- **Zero vendor lock-in:** Users who back up their BIP-39 mnemonic can recover BTC, LTC, BCH, DOGE, EVM, and Solana funds using independent open-source wallets.
- **Official test-vector conformance:** Implementations are validated directly against BIP-32/BIP-84 vectors and SLIP-0010 Ed25519 Test Vector 1 (`seed = 000102030405060708090a0b0c0d0e0f`).

## Legacy Migration Model (Read-Only Sweep)

When migrating existing users off any legacy or custom key-derivation scheme:

1. **Never generate new receive addresses** on legacy derivation paths.
2. **Retain legacy derivation strictly as a read-only recovery/sweep path** so pre-existing UTXOs or token balances remain discoverable and spendable into standard BIP-44/84 or SLIP-0010 addresses.
3. **Route all change outputs onto the new standard HD paths** so normal wallet activity naturally migrates balances forward without forced on-chain sweeps.
