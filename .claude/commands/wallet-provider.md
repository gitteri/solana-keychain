# Wallet Provider Integration Guide

This skill teaches you how to integrate any supported wallet provider from `solana-keychain` into a Rust or TypeScript application. The library provides a unified `SolanaSigner` trait / interface across seven backends: **Memory**, **Vault**, **Privy**, **Turnkey**, **AWS KMS**, **Fireblocks**, and **GCP KMS**.

---

## Step 1 — Choose Your Provider

| Provider | Best For | Key Stored In | Auth Method |
|----------|----------|---------------|-------------|
| **Memory** | Local dev / testing | Process memory | None |
| **Vault** | Self-hosted infra | HashiCorp Vault Transit | Vault token |
| **Privy** | Consumer apps / embedded wallets | Privy cloud | App ID + secret |
| **Turnkey** | Enterprise / MPC wallets | Turnkey cloud (MPC) | P256 ECDSA stamp |
| **AWS KMS** | AWS-native infrastructure | AWS KMS (Ed25519 key) | IAM / env vars |
| **Fireblocks** | Institutional custody | Fireblocks vault | API key + RSA JWT |
| **GCP KMS** | GCP-native infrastructure | GCP KMS (Ed25519 key) | Application Default Creds |

---

## Step 2 — Add the Dependency

### Rust (Cargo.toml)

Add `solana-keychain` with the feature flag for your chosen provider. Only enable the features you need — each adds dependencies.

```toml
[dependencies]
# Choose ONE or more backends:
solana-keychain = { version = "0.3", features = ["memory"] }           # local dev
solana-keychain = { version = "0.3", features = ["vault"] }            # HashiCorp Vault
solana-keychain = { version = "0.3", features = ["privy"] }            # Privy
solana-keychain = { version = "0.3", features = ["turnkey"] }          # Turnkey
solana-keychain = { version = "0.3", features = ["aws_kms"] }          # AWS KMS
solana-keychain = { version = "0.3", features = ["fireblocks"] }       # Fireblocks
solana-keychain = { version = "0.3", features = ["gcp_kms"] }          # GCP KMS
solana-keychain = { version = "0.3", features = ["all"] }              # all backends

# SDK version (pick one, default is sdk-v2):
# features = ["memory", "sdk-v2"]   ← Solana SDK 2.3.x (default)
# features = ["memory", "sdk-v3"]   ← Solana SDK 3.x
```

### TypeScript (pnpm / npm)

```bash
# Core package (required)
pnpm add @solana/keychain

# Add provider-specific package:
pnpm add @solana/keychain-memory      # local dev
pnpm add @solana/keychain-vault       # HashiCorp Vault
pnpm add @solana/keychain-privy       # Privy
pnpm add @solana/keychain-turnkey     # Turnkey
pnpm add @solana/keychain-aws-kms     # AWS KMS
pnpm add @solana/keychain-fireblocks  # Fireblocks
pnpm add @solana/keychain-gcp-kms     # GCP KMS
```

---

## Step 3 — Provider Setup

### Memory Signer (local dev / testing)

No external credentials needed. Accepts a keypair in three formats.

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// Option A: Base58-encoded private key
let signer = Signer::from_memory("4wBqpZM9k69W87s8...")?;

// Option B: U8Array string (64-byte keypair as "[0,1,2,...,63]")
let signer = Signer::from_memory("[12,34,56,...]")?;

// Option C: Path to a Solana JSON keypair file
let signer = Signer::from_memory("/path/to/keypair.json")?;
```

**TypeScript:**
```typescript
import { createMemorySigner } from '@solana/keychain-memory';

const signer = await createMemorySigner({
  privateKey: '4wBqpZM9k69W87s8...',  // Base58 or Uint8Array
});
```

**Environment variables (recommended for secrets):**
```bash
export SOLANA_PRIVATE_KEY="4wBqpZM9k69W87s8..."
```
```rust
let signer = Signer::from_memory(&std::env::var("SOLANA_PRIVATE_KEY")?)?;
```

---

### Vault Signer (HashiCorp Vault Transit engine)

**Prerequisites:**
- Vault instance with Transit secrets engine enabled
- An `ed25519` key created in Transit
- A Vault token with `sign` capability on the key path

**Required credentials:**
| Variable | Description |
|----------|-------------|
| `VAULT_ADDR` | Full URL to Vault (e.g. `https://vault.example.com`) |
| `VAULT_TOKEN` | Authentication token |
| `VAULT_KEY_NAME` | Transit engine key name |
| `VAULT_PUBLIC_KEY` | Base58 Solana public key (must match the Vault key) |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

let signer = Signer::from_vault(
    std::env::var("VAULT_ADDR")?,
    std::env::var("VAULT_TOKEN")?,
    std::env::var("VAULT_KEY_NAME")?,
    std::env::var("VAULT_PUBLIC_KEY")?,
)?;
```

**TypeScript:**
```typescript
import { createVaultSigner } from '@solana/keychain-vault';

const signer = await createVaultSigner({
  vaultAddr: process.env.VAULT_ADDR!,
  token: process.env.VAULT_TOKEN!,
  keyName: process.env.VAULT_KEY_NAME!,
  publicKey: process.env.VAULT_PUBLIC_KEY!,
});
```

**Important:** The `publicKey` you pass must correspond to the actual public key of the Transit key. Vault signs the payload remotely — the library does NOT derive the public key from Vault; you supply it manually.

---

### Privy Signer

**Prerequisites:**
- A Privy app with an embedded server wallet created
- App ID, App Secret, and Wallet ID from the Privy dashboard

**Required credentials:**
| Variable | Description |
|----------|-------------|
| `PRIVY_APP_ID` | Your Privy application ID |
| `PRIVY_APP_SECRET` | Your Privy application secret |
| `PRIVY_WALLET_ID` | The embedded wallet's ID |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// from_privy is async — it calls init() internally to fetch the public key
let signer = Signer::from_privy(
    std::env::var("PRIVY_APP_ID")?,
    std::env::var("PRIVY_APP_SECRET")?,
    std::env::var("PRIVY_WALLET_ID")?,
).await?;
```

**TypeScript:**
```typescript
import { createPrivySigner } from '@solana/keychain-privy';

const signer = await createPrivySigner({
  appId: process.env.PRIVY_APP_ID!,
  appSecret: process.env.PRIVY_APP_SECRET!,
  walletId: process.env.PRIVY_WALLET_ID!,
});
```

**Critical:** `Signer::from_privy()` (and the underlying `PrivySigner::init()`) fetches the public key from `https://api.privy.io/v1/wallets/{wallet_id}`. Do **not** try to use a `PrivySigner` before `init()` is called — `pubkey()` will return the default (zeroed) public key and signing will fail.

---

### Turnkey Signer

**Prerequisites:**
- A Turnkey organization with a Solana private key configured
- An API key pair (P256/ECDSA) for request signing

**Required credentials:**
| Variable | Description |
|----------|-------------|
| `TURNKEY_API_PUBLIC_KEY` | Hex-encoded P256 API public key |
| `TURNKEY_API_PRIVATE_KEY` | Hex-encoded P256 API private key |
| `TURNKEY_ORGANIZATION_ID` | Your Turnkey organization UUID |
| `TURNKEY_PRIVATE_KEY_ID` | ID of the Solana private key in Turnkey |
| `TURNKEY_PUBLIC_KEY` | Base58 Solana public key (must match the Turnkey key) |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

let signer = Signer::from_turnkey(
    std::env::var("TURNKEY_API_PUBLIC_KEY")?,
    std::env::var("TURNKEY_API_PRIVATE_KEY")?,
    std::env::var("TURNKEY_ORGANIZATION_ID")?,
    std::env::var("TURNKEY_PRIVATE_KEY_ID")?,
    std::env::var("TURNKEY_PUBLIC_KEY")?,
)?;
```

**TypeScript:**
```typescript
import { createTurnkeySigner } from '@solana/keychain-turnkey';

const signer = await createTurnkeySigner({
  apiPublicKey: process.env.TURNKEY_API_PUBLIC_KEY!,
  apiPrivateKey: process.env.TURNKEY_API_PRIVATE_KEY!,
  organizationId: process.env.TURNKEY_ORGANIZATION_ID!,
  privateKeyId: process.env.TURNKEY_PRIVATE_KEY_ID!,
  publicKey: process.env.TURNKEY_PUBLIC_KEY!,
});
```

**How request signing works:** Each API call to Turnkey is authenticated with an `X-Stamp` header — a P256 ECDSA signature over the request body using your API private key. The library handles this automatically.

---

### AWS KMS Signer

**Prerequisites:**
- An AWS KMS key of type `ECC_NIST_EDWARDS25519` (Ed25519) with signing enabled
- IAM credentials with `kms:Sign` and `kms:DescribeKey` permissions

**Required credentials:** Set via standard AWS credential chain (env vars, `~/.aws/credentials`, or IAM role):
```bash
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"      # or set via region param
```

| Variable | Description |
|----------|-------------|
| `KMS_KEY_ID` | KMS key ARN or key ID |
| `KMS_PUBLIC_KEY` | Base58 Solana public key (must match the KMS key) |
| `AWS_DEFAULT_REGION` | AWS region (optional if already configured) |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// from_aws_kms is async — builds the AWS SDK client
let signer = Signer::from_aws_kms(
    std::env::var("KMS_KEY_ID")?,
    std::env::var("KMS_PUBLIC_KEY")?,
    std::env::var("AWS_DEFAULT_REGION").ok(),  // None = use SDK default
).await?;
```

**TypeScript:**
```typescript
import { createAwsKmsSigner } from '@solana/keychain-aws-kms';

const signer = await createAwsKmsSigner({
  keyId: process.env.KMS_KEY_ID!,
  publicKey: process.env.KMS_PUBLIC_KEY!,
  region: process.env.AWS_DEFAULT_REGION,
});
```

**Key requirement:** The KMS key must use the `ECC_NIST_EDWARDS25519` key spec. RSA and standard ECDSA keys are not supported. The key must be in `ENABLED` state.

---

### Fireblocks Signer

**Prerequisites:**
- A Fireblocks account with API access enabled
- An API key and RSA private key (PEM format) for JWT authentication
- A vault account holding SOL (or SOL_TEST for devnet)

**Required credentials:**
| Variable | Description |
|----------|-------------|
| `FIREBLOCKS_API_KEY` | Your Fireblocks API key UUID |
| `FIREBLOCKS_PRIVATE_KEY_PEM` | RSA private key in PEM format (for JWT signing) |
| `FIREBLOCKS_VAULT_ACCOUNT_ID` | Vault account ID (numeric string) |
| `FIREBLOCKS_ASSET_ID` | Asset ID: `"SOL"` (mainnet) or `"SOL_TEST"` (devnet) |

**Rust:**
```rust
use solana_keychain::{Signer, FireblocksSignerConfig, SolanaSigner};

let config = FireblocksSignerConfig {
    api_key: std::env::var("FIREBLOCKS_API_KEY")?,
    private_key_pem: std::env::var("FIREBLOCKS_PRIVATE_KEY_PEM")?,
    vault_account_id: std::env::var("FIREBLOCKS_VAULT_ACCOUNT_ID")?,
    asset_id: std::env::var("FIREBLOCKS_ASSET_ID").ok(), // default: "SOL"
    api_base_url: None,          // default: https://api.fireblocks.io
    poll_interval_ms: None,      // default: 1000ms
    max_poll_attempts: None,     // default: 300 (5 minutes total)
    use_program_call: None,      // default: false (RAW signing)
};

// from_fireblocks is async — calls init() to fetch the deposit address / public key
let signer = Signer::from_fireblocks(config).await?;
```

**TypeScript:**
```typescript
import { createFireblocksSigner } from '@solana/keychain-fireblocks';

const signer = await createFireblocksSigner({
  apiKey: process.env.FIREBLOCKS_API_KEY!,
  privateKeyPem: process.env.FIREBLOCKS_PRIVATE_KEY_PEM!,
  vaultAccountId: process.env.FIREBLOCKS_VAULT_ACCOUNT_ID!,
  assetId: process.env.FIREBLOCKS_ASSET_ID ?? 'SOL',
});
```

**Signing modes:**
- `use_program_call: false` (default) — RAW signing: signs transaction bytes, does NOT broadcast. You must submit the transaction yourself.
- `use_program_call: true` — PROGRAM_CALL: Fireblocks broadcasts the transaction to Solana automatically after signing.

**Critical:** `Signer::from_fireblocks()` calls `init()` internally. Like Privy, do not construct a `FireblocksSigner` directly without calling `init()` first.

---

### GCP KMS Signer

**Prerequisites:**
- A GCP KMS key with algorithm `EC_SIGN_ED25519` in an enabled state
- Application Default Credentials configured (`gcloud auth application-default login`)

**Required credentials:** Set via ADC (auto-discovered):
```bash
gcloud auth application-default login
# or set GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
```

| Variable | Description |
|----------|-------------|
| `GCP_KMS_KEY_NAME` | Full resource name: `projects/PROJECT/locations/LOCATION/keyRings/RING/cryptoKeys/KEY/cryptoKeyVersions/VERSION` |
| `GCP_KMS_PUBLIC_KEY` | Base58 Solana public key (must match the KMS key) |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// from_gcp_kms is async — builds the GCP KMS client
let signer = Signer::from_gcp_kms(
    std::env::var("GCP_KMS_KEY_NAME")?,
    std::env::var("GCP_KMS_PUBLIC_KEY")?,
).await?;
```

**TypeScript:**
```typescript
import { createGcpKmsSigner } from '@solana/keychain-gcp-kms';

const signer = await createGcpKmsSigner({
  keyName: process.env.GCP_KMS_KEY_NAME!,
  publicKey: process.env.GCP_KMS_PUBLIC_KEY!,
});
```

**Key requirement:** The key version must use `EC_SIGN_ED25519` (PureEdDSA). The key must be in `ENABLED` state. Using `DESTROY_SCHEDULED` or `DISABLED` versions will cause `is_available()` to return false.

---

## Step 4 — Use the Signer

All providers implement the same `SolanaSigner` trait. Once constructed, usage is identical.

### Rust

```rust
use solana_keychain::SolanaSigner;
use solana_sdk::transaction::Transaction;

// Check the signer is reachable before use
if !signer.is_available().await {
    eprintln!("Signer backend is not healthy");
    return Err(...);
}

// Get the public key (wallet address)
let pubkey = signer.pubkey();
println!("Signing with: {pubkey}");

// Sign a transaction
let (base64_tx, signature) = signer.sign_transaction(&mut tx).await?;

// Sign a raw message
let signature = signer.sign_message(b"hello solana").await?;

// Partially sign (for multi-sig workflows)
let (base64_partial_tx, signature) = signer.sign_partial_transaction(&mut tx).await?;
```

### TypeScript

```typescript
import { SolanaSigner } from '@solana/keychain';

// Check the signer is reachable
const healthy = await signer.isAvailable();
if (!healthy) throw new Error('Signer backend unavailable');

// Get the public key
const pubkey = signer.publicKey;

// Sign a transaction
const { transaction, signature } = await signer.signTransaction(tx);

// Sign a message
const sig = await signer.signMessage(Buffer.from('hello solana'));
```

---

## Step 5 — Error Handling

All errors are returned as `SignerError` variants. Match on them for specific recovery logic:

```rust
use solana_keychain::SignerError;

match signer.sign_transaction(&mut tx).await {
    Ok((base64_tx, sig)) => { /* success */ }
    Err(SignerError::RemoteApiError(msg)) => {
        // Network/API failure — consider retry logic
        eprintln!("Remote API error: {msg}");
    }
    Err(SignerError::NotAvailable(msg)) => {
        // Backend is down or misconfigured
        eprintln!("Signer not available: {msg}");
    }
    Err(SignerError::InvalidPublicKey(msg)) => {
        // Check your public key env var matches the actual key
        eprintln!("Invalid public key: {msg}");
    }
    Err(e) => eprintln!("Signing failed: {e}"),
}
```

---

## Common Pitfalls

### 1. Forgetting `init()` for Privy / Fireblocks
The `Signer::from_privy()` and `Signer::from_fireblocks()` factory methods call `init()` automatically. If you construct `PrivySigner` or `FireblocksSigner` directly, you **must** call `.init().await?` before any other method. Without it, `pubkey()` returns `Pubkey::default()` (all zeros) and signing will fail.

### 2. Public key mismatch
For Vault, Turnkey, AWS KMS, and GCP KMS you supply the public key manually. This key **must** exactly match the public key of the remote signing key. If they differ, signatures will be invalid (the wrong public key gets embedded in transactions). Derive the Base58 public key from your provider's dashboard or API, not by guessing.

### 3. Missing Cargo feature flag
If you get a compile error like `method from_vault not found`, you haven't enabled the feature. Add `features = ["vault"]` to your `Cargo.toml` dependency entry. The `all` feature enables every backend.

### 4. Fireblocks signing mode
If you use `use_program_call: true`, Fireblocks broadcasts the transaction automatically. Do not also submit it yourself or the transaction will be sent twice. Use `use_program_call: false` (default) when you want to control submission timing.

### 5. Fireblocks polling timeout
By default, Fireblocks polls for up to 300 attempts × 1000ms = 5 minutes. For high-volume apps, reduce `poll_interval_ms` and `max_poll_attempts` to fail faster.

### 6. AWS / GCP key algorithm
Both AWS KMS and GCP KMS require **Ed25519** keys specifically. AWS key spec: `ECC_NIST_EDWARDS25519`. GCP algorithm: `EC_SIGN_ED25519`. Secp256k1, RSA, or other ECDSA algorithms will not produce valid Solana signatures.

### 7. Turnkey signature padding
Turnkey returns r and s signature components which may be shorter than 32 bytes. The library right-pads them automatically — this is handled internally and you do not need to do anything special.

---

## Security Notes

- Never log or commit private keys, tokens, or PEM files. Use environment variables or a secrets manager.
- The library redacts sensitive values from error messages by default. Enable the `unsafe-debug` feature **only** in local development for full API response logging.
- This library has **not been audited**. Do not use with real funds in production without an independent security review.
- For production deployments, prefer cloud KMS providers (AWS KMS, GCP KMS) or institutional custody (Fireblocks) over memory signers.
