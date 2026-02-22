Help the user integrate a wallet signing provider from `solana-keychain` into their application.
Ask which provider they want to use if they haven't specified one, then walk them through the
exact setup for that provider using the reference below. Correct any code they share that
doesn't match the actual API shown here — the TypeScript signers are class-based constructors,
not factory functions.

---

# Wallet Provider Integration Reference

`solana-keychain` provides a unified `SolanaSigner` interface across seven backends.

## Choosing a Provider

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

## Step 1 — Add the Dependency

### Rust (Cargo.toml)

Add one `solana-keychain` entry. List the backend features you need — each backend is
independently opt-in; unused ones compile to nothing.

```toml
[dependencies]
# Pick the backend(s) you need, e.g. for Privy on Solana SDK v2:
solana-keychain = { version = "0.3", features = ["privy", "sdk-v2"] }

# Available backend features:  memory | vault | privy | turnkey | aws_kms | fireblocks | gcp_kms | all
# SDK version features:         sdk-v2 (default, Solana 2.3.x) | sdk-v3 (Solana 3.x)
# Exactly one SDK version must be enabled; at least one backend must be enabled.
```

### TypeScript (pnpm / npm)

`@solana/keychain` is the main package (re-exports all backends). Install it plus the
provider-specific package you need:

```bash
# Option A — install everything via the umbrella package
pnpm add @solana/keychain

# Option B — install only what you need (smaller bundle)
pnpm add @solana/keychain-core            # always required as a peer
pnpm add @solana/keychain-vault           # HashiCorp Vault
pnpm add @solana/keychain-privy           # Privy
pnpm add @solana/keychain-turnkey         # Turnkey
pnpm add @solana/keychain-aws-kms         # AWS KMS
pnpm add @solana/keychain-fireblocks      # Fireblocks
pnpm add @solana/keychain-gcp-kms         # GCP KMS
# Note: there is no @solana/keychain-memory package
```

---

## Step 2 — Provider Setup

### Memory (Rust only — local dev / testing)

No external credentials. Accepts three key formats.

```rust
use solana_keychain::{Signer, SolanaSigner};

// Base58-encoded private key
let signer = Signer::from_memory("4wBqpZM9k69W87s8...")?;

// U8Array string — 64-byte keypair as "[0,1,2,...,63]"
let signer = Signer::from_memory("[12,34,56,78,...]")?;

// Path to a Solana JSON keypair file
let signer = Signer::from_memory("/path/to/keypair.json")?;

// From an env var (recommended — keep keys out of source)
let signer = Signer::from_memory(&std::env::var("SOLANA_PRIVATE_KEY")?)?;
```

> There is no TypeScript memory signer package. Use a devnet wallet or test fixture instead.

---

### Vault (HashiCorp Vault Transit engine)

**Prerequisites:**
- Transit secrets engine enabled
- An `ed25519` key in Transit: `vault write transit/keys/my-key type=ed25519`
- Token with `sign` capability on `transit/sign/<key-name>`

**Env vars:**
| Variable | Description |
|----------|-------------|
| `VAULT_ADDR` | Full Vault URL, e.g. `https://vault.example.com` |
| `VAULT_TOKEN` | Authentication token |
| `VAULT_KEY_NAME` | Transit key name |
| `VAULT_PUBLIC_KEY` | Base58 Solana public key matching the Vault key |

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
import { VaultSigner } from '@solana/keychain-vault';

const signer = new VaultSigner({
    vaultAddr:  process.env.VAULT_ADDR!,
    vaultToken: process.env.VAULT_TOKEN!,   // field is vaultToken, not token
    keyName:    process.env.VAULT_KEY_NAME!,
    publicKey:  process.env.VAULT_PUBLIC_KEY!,
    // requestDelayMs?: number   (optional, ms between concurrent requests)
});
```

> The `publicKey` you pass must exactly match the actual public key of the Vault Transit key.
> The library does NOT fetch it from Vault — you supply it manually.

---

### Privy

**Prerequisites:**
- A Privy app with a server wallet created
- App ID, App Secret, and Wallet ID from the Privy dashboard

**Env vars:**
| Variable | Description |
|----------|-------------|
| `PRIVY_APP_ID` | Privy application ID |
| `PRIVY_APP_SECRET` | Privy application secret |
| `PRIVY_WALLET_ID` | The server wallet's ID |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// from_privy is async — calls init() internally to fetch the public key
let signer = Signer::from_privy(
    std::env::var("PRIVY_APP_ID")?,
    std::env::var("PRIVY_APP_SECRET")?,
    std::env::var("PRIVY_WALLET_ID")?,
).await?;
```

**TypeScript:**
```typescript
import { PrivySigner } from '@solana/keychain-privy';

// PrivySigner has a private constructor — use the static async factory
const signer = await PrivySigner.create({
    appId:     process.env.PRIVY_APP_ID!,
    appSecret: process.env.PRIVY_APP_SECRET!,
    walletId:  process.env.PRIVY_WALLET_ID!,
    // requestDelayMs?: number
});
```

> `PrivySigner.create()` fetches the public key from Privy during construction.
> Do not call `new PrivySigner()` directly — the constructor is private.

---

### Turnkey

**Prerequisites:**
- A Turnkey organization with a Solana key
- An API key pair (P256) for request authentication

**Env vars:**
| Variable | Description |
|----------|-------------|
| `TURNKEY_API_PUBLIC_KEY` | Hex-encoded P256 API public key |
| `TURNKEY_API_PRIVATE_KEY` | Hex-encoded P256 API private key |
| `TURNKEY_ORGANIZATION_ID` | Turnkey organization UUID |
| `TURNKEY_PRIVATE_KEY_ID` | ID of the Solana private key in Turnkey |
| `TURNKEY_PUBLIC_KEY` | Base58 Solana public key matching the Turnkey key |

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
import { TurnkeySigner } from '@solana/keychain-turnkey';

const signer = new TurnkeySigner({
    apiPublicKey:   process.env.TURNKEY_API_PUBLIC_KEY!,
    apiPrivateKey:  process.env.TURNKEY_API_PRIVATE_KEY!,
    organizationId: process.env.TURNKEY_ORGANIZATION_ID!,
    privateKeyId:   process.env.TURNKEY_PRIVATE_KEY_ID!,
    publicKey:      process.env.TURNKEY_PUBLIC_KEY!,
    // requestDelayMs?: number
});
```

> Each API call is authenticated with an `X-Stamp` header — a P256 ECDSA signature over the
> request body using your API private key. This is handled automatically.

---

### AWS KMS

**Prerequisites:**
- A KMS key with key spec `ECC_NIST_EDWARDS25519` and usage `SIGN_VERIFY`
- IAM permissions: `kms:Sign`, `kms:DescribeKey`

```bash
# Create the key via CLI
aws kms create-key \
  --key-spec ECC_NIST_EDWARDS25519 \
  --key-usage SIGN_VERIFY \
  --description "Solana signing key"
```

**Env vars** (standard AWS credential chain):
```bash
export AWS_ACCESS_KEY_ID="AKIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="us-east-1"
```

| Variable | Description |
|----------|-------------|
| `KMS_KEY_ID` | KMS key ARN or ID |
| `KMS_PUBLIC_KEY` | Base58 Solana public key matching the KMS key |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// Async — builds the AWS SDK client with automatic credential discovery
let signer = Signer::from_aws_kms(
    std::env::var("KMS_KEY_ID")?,
    std::env::var("KMS_PUBLIC_KEY")?,
    std::env::var("AWS_DEFAULT_REGION").ok(), // None = use SDK default
).await?;
```

**TypeScript:**
```typescript
import { AwsKmsSigner } from '@solana/keychain-aws-kms';

const signer = new AwsKmsSigner({
    keyId:     process.env.KMS_KEY_ID!,
    publicKey: process.env.KMS_PUBLIC_KEY!,
    region:    process.env.AWS_DEFAULT_REGION, // optional
    // credentials?: { accessKeyId, secretAccessKey, sessionToken? }
    // requestDelayMs?: number
});
```

> Key must be in `ENABLED` state and use `ECC_NIST_EDWARDS25519` specifically.
> RSA and secp256k1 keys will not produce valid Solana signatures.

---

### Fireblocks

**Prerequisites:**
- Fireblocks account with API access
- API key + RSA 4096 private key (PEM) for JWT authentication
- Vault account holding SOL or SOL_TEST

**Env vars:**
| Variable | Description |
|----------|-------------|
| `FIREBLOCKS_API_KEY` | Fireblocks API key UUID |
| `FIREBLOCKS_PRIVATE_KEY_PEM` | RSA private key in PEM format |
| `FIREBLOCKS_VAULT_ACCOUNT_ID` | Vault account ID (numeric string) |
| `FIREBLOCKS_ASSET_ID` | `"SOL"` (mainnet) or `"SOL_TEST"` (devnet) |

**Rust:**
```rust
use solana_keychain::{Signer, FireblocksSignerConfig, SolanaSigner};

let config = FireblocksSignerConfig {
    api_key:            std::env::var("FIREBLOCKS_API_KEY")?,
    private_key_pem:    std::env::var("FIREBLOCKS_PRIVATE_KEY_PEM")?,
    vault_account_id:   std::env::var("FIREBLOCKS_VAULT_ACCOUNT_ID")?,
    asset_id:           std::env::var("FIREBLOCKS_ASSET_ID").ok(), // default: "SOL"
    api_base_url:       None,   // default: https://api.fireblocks.io
    poll_interval_ms:   None,   // default: 1000 ms
    max_poll_attempts:  None,   // default: 300 attempts (5 min)
    use_program_call:   None,   // default: false (RAW signing)
};

// Async — calls init() internally to fetch the public key
let signer = Signer::from_fireblocks(config).await?;
```

**TypeScript:**
```typescript
import { FireblocksSigner } from '@solana/keychain-fireblocks';

const signer = new FireblocksSigner({
    apiKey:          process.env.FIREBLOCKS_API_KEY!,
    privateKeyPem:   process.env.FIREBLOCKS_PRIVATE_KEY_PEM!,
    vaultAccountId:  process.env.FIREBLOCKS_VAULT_ACCOUNT_ID!,
    assetId:         process.env.FIREBLOCKS_ASSET_ID ?? 'SOL',
    // apiBaseUrl?:       string       (default: https://api.fireblocks.io)
    // pollIntervalMs?:   number       (default: 1000 ms)
    // maxPollAttempts?:  number       (default: 60 attempts)
    // useProgramCall?:   boolean      (default: false — RAW signing)
    // requestDelayMs?:   number
});

// TypeScript does NOT auto-call init() — you must call it before use
await signer.init();
```

**Signing modes:**
- `use_program_call: false` / `useProgramCall: false` (default) — RAW: signs bytes only, you broadcast.
- `use_program_call: true` / `useProgramCall: true` — PROGRAM_CALL: Fireblocks broadcasts automatically.

> Rust default `max_poll_attempts` is 300 (5 min); TypeScript default is 60 (1 min).
> Tune `poll_interval_ms`/`pollIntervalMs` and `max_poll_attempts`/`maxPollAttempts` for your latency needs.

---

### GCP KMS

**Prerequisites:**
- A KMS key with algorithm `EC_SIGN_ED25519` and purpose `ASYMMETRIC_SIGN`
- Application Default Credentials configured

```bash
# Create the key via CLI
gcloud kms keys create my-key \
  --keyring=my-keyring \
  --location=us-east1 \
  --purpose=asymmetric-signing \
  --default-algorithm=ec-sign-ed25519

# Configure credentials
gcloud auth application-default login
# or: export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
```

**Env vars:**
| Variable | Description |
|----------|-------------|
| `GCP_KMS_KEY_NAME` | Full resource name: `projects/P/locations/L/keyRings/R/cryptoKeys/K/cryptoKeyVersions/V` |
| `GCP_KMS_PUBLIC_KEY` | Base58 Solana public key matching the KMS key |

**Rust:**
```rust
use solana_keychain::{Signer, SolanaSigner};

// Async — builds the GCP KMS client with automatic credential discovery
let signer = Signer::from_gcp_kms(
    std::env::var("GCP_KMS_KEY_NAME")?,
    std::env::var("GCP_KMS_PUBLIC_KEY")?,
).await?;
```

**TypeScript:**
```typescript
import { GcpKmsSigner } from '@solana/keychain-gcp-kms';

const signer = new GcpKmsSigner({
    keyName:   process.env.GCP_KMS_KEY_NAME!,
    publicKey: process.env.GCP_KMS_PUBLIC_KEY!,
    // requestDelayMs?: number
});
```

> Key must be in `ENABLED` state and use `EC_SIGN_ED25519`. Other algorithms are incompatible.

---

## Step 3 — Use the Signer

All providers implement the same interface. Once constructed, usage is identical.

### Rust

```rust
use solana_keychain::SolanaSigner;

// Health check before use
if !signer.is_available().await {
    return Err(SignerError::NotAvailable("backend unreachable".into()));
}

let pubkey = signer.pubkey();
println!("Signing with: {pubkey}");

// Sign a full transaction (returns base64-encoded tx + signature)
let (base64_tx, signature) = signer.sign_transaction(&mut tx).await?;

// Sign raw bytes (e.g. a message or off-chain payload)
let signature = signer.sign_message(b"hello solana").await?;

// Partially sign — for multi-sig workflows (requireAllSignatures: false)
let (base64_partial_tx, signature) = signer.sign_partial_transaction(&mut tx).await?;
```

### TypeScript

The TypeScript signers implement `@solana/kit`'s `TransactionPartialSigner` and
`MessagePartialSigner` — they take arrays and return arrays of `SignatureDictionary`.

```typescript
import type { SolanaSigner } from '@solana/keychain-core';

// Health check
const healthy = await signer.isAvailable();
if (!healthy) throw new Error('Signer backend unavailable');

// Address (equivalent of pubkey)
const address = signer.address;

// Sign one or more transactions (returns SignatureDictionary[])
const [sigDict] = await signer.signTransactions([tx]);

// Sign one or more messages
const [msgSigDict] = await signer.signMessages([{ content: new Uint8Array([1, 2, 3]) }]);
```

---

## Step 4 — Error Handling (Rust)

```rust
use solana_keychain::SignerError;

match signer.sign_transaction(&mut tx).await {
    Ok((base64_tx, sig)) => { /* success */ }
    Err(SignerError::RemoteApiError(msg)) => {
        // HTTP/API failure — consider retry with backoff
        eprintln!("Remote API error: {msg}");
    }
    Err(SignerError::NotAvailable(msg)) => {
        // Backend down or misconfigured — check credentials/connectivity
        eprintln!("Signer not available: {msg}");
    }
    Err(SignerError::InvalidPublicKey(msg)) => {
        // Public key env var doesn't match the actual remote key
        eprintln!("Invalid public key: {msg}");
    }
    Err(e) => eprintln!("Signing failed: {e}"),
}
```

---

## Common Pitfalls

**1. TypeScript Fireblocks: forgetting `init()`**
Unlike the Rust `Signer::from_fireblocks()`, the TypeScript `FireblocksSigner` constructor is
synchronous and does NOT fetch the public key. You must call `await signer.init()` before any
signing call or `isAvailable()`.

**2. TypeScript Privy: using `new` instead of `PrivySigner.create()`**
`PrivySigner` has a private constructor. Always use the static async factory:
`const signer = await PrivySigner.create(config)`.

**3. Public key mismatch (Vault / Turnkey / AWS KMS / GCP KMS)**
These providers require you to supply the public key manually. It must exactly match the key
material held by the remote service. Derive it from your provider's dashboard or CLI — don't
guess or copy from a different key.

**4. Missing Cargo feature flag**
`method from_vault not found` means the `vault` feature isn't enabled. Each backend is
opt-in; add it to the `features` list in `Cargo.toml`. The `all` feature enables all backends.

**5. Invalid Cargo.toml — duplicate dependency lines**
You can only have one `solana-keychain = ...` entry. List multiple features in one array:
```toml
solana-keychain = { version = "0.3", features = ["vault", "privy", "sdk-v2"] }
```

**6. Fireblocks: double-broadcasting with `use_program_call: true`**
When `useProgramCall`/`use_program_call` is `true`, Fireblocks submits the transaction.
Do not also submit it yourself — it will be sent twice.

**7. AWS / GCP key algorithm**
Both require Ed25519 specifically. AWS: `ECC_NIST_EDWARDS25519`. GCP: `EC_SIGN_ED25519`.
RSA, secp256k1, and standard ECDSA P-256 keys will not produce valid Solana signatures.

---

## Security Notes

- Never log or commit private keys, tokens, or PEM files. Load them from env vars or a secrets manager.
- Error messages redact sensitive values by default. The `unsafe-debug` Cargo feature enables full
  API response logging — use it only in local development.
- This library has **not been audited**. Do not use with real funds without a security review.
- For production, prefer cloud KMS (AWS KMS, GCP KMS) or institutional custody (Fireblocks)
  over the memory signer.
