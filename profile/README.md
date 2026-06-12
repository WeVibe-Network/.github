<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:02100a,100:2fe07a&height=220&section=header&text=WeVibe%20Network&fontColor=54f59a&fontSize=64&fontAlignY=36&desc=Your%20team's%20memory,%20on-chain&descAlignY=58&descSize=22" alt="WeVibe Network" width="100%" />

### a real social layer for vibe coders

`// memory as social contribution = reputation`

<br/>

[![Status](https://img.shields.io/badge/status-alpha-ffc266?style=for-the-badge)](https://github.com/WeVibe-Network)
[![Repositories](https://img.shields.io/badge/repos-12-54f59a?style=for-the-badge)](https://github.com/orgs/WeVibe-Network/repositories)
[![License](https://img.shields.io/badge/license-Apache--2.0-82aaff?style=for-the-badge)](https://github.com/WeVibe-Network/wevibe-docs/blob/main/LICENSE)
[![Follow on X](https://img.shields.io/badge/follow-%40WeVibe__Network-0a0a0a?style=for-the-badge&logo=x&logoColor=white)](https://x.com/WeVibe_Network)

</div>

---

## What is WeVibe?

WeVibe is a **protocol** for capturing verified technical insights from AI coding sessions, storing them as encrypted, human-curated memory, and recalling them into future sessions through a local approval gate. State — memory provenance, org membership, reputation, and economics — is anchored on a sovereign **Cosmos SDK + CometBFT** appchain; encryption, decryption, sanitization, and context injection run **locally** on the contributor's machine.

It is a protocol with open, auditable data surfaces rather than a single closed SaaS: the chain is the source of truth, the display layer is a forkable client over chain RPC, and the network is **non-custodial** (it holds no user or org funds).

> **Status: alpha / testnet.** The chain, hub, local client, and plugin each do one narrow job today. Interfaces, schema, and economics may change before mainnet.

---

## Architecture

WeVibe splits into four cooperating tiers — a local client, the hub, a proxy re-encryption (PRE) boundary, and the chain:

```
Contribution path
  Coding agent (OpenCode + plugin)
    └─ wevibe-mcp (local)        extract → embed → AES-256-GCM(DEK) → seal DEK to moderator key → Ed25519-sign
        └─ wevibe-hub            verify sig + hash, hold ciphertext in the moderation queue
            └─ dashboard         leader/moderator reviews plaintext locally, approves
                └─ wevibe-chain  wallet-signed MsgApproveMemory broadcast directly to chain RPC

Recall path
  Coding agent (OpenCode + plugin)
    └─ wevibe-mcp (local)        signed query → hub
        └─ wevibe-hub            Qdrant vector search + capped keyword boost; serves ciphertext only
            └─ wevibe-umbral     PRE re-encrypts the wrapped DEK to the member key (never sees plaintext)
        └─ wevibe-mcp (local)    local PRE decrypt → wevibe-guard scan → human approval gate → inject

Display path
  wevibe-social-graph            reads chain state over REST/RPC → public profiles + badges (read-time, forkable)
```

- **Encryption boundary.** Each memory is encrypted with a unique AES-256-GCM data key (DEK). The DEK is sealed to the moderator's X25519 key at submit, re-wrapped under the org's epoch key on approval, and re-encrypted to a member's key at recall via Umbral proxy re-encryption inside an isolated sidecar. The hub serves ciphertext and never holds a plaintext DEK or plaintext memory content. *Honest scope: the hub does hold clean embeddings and plaintext keyword weights — a lossy "semantic shadow" of each memory — so while the hub cannot decrypt content, it is not the case that nothing content-derived ever leaves the machine.*
- **Memory model.** A memory is a single situation-centric retrieval card (`insight` / `context` / `avoid` / `stack`). Keywords are generated in the contributor's local extraction pass and curated by the org leader at batch approval. Recall ranks by vector similarity plus a capped additive keyword boost (`final = vector + γ·keyword_overlap`, γ≈0.1) — a boost, not a hard gate.
- **Human approval gate.** Gated approval before any memory enters an agent's context is the locked product default. *Alpha status: the injection gate is defined but not yet wired into the recall path, so recall injection is currently ungated — a known, tracked defect that blocks general external use.*
- **Identity.** Each participant holds an Ed25519 protocol-identity key with an associated X25519 key for encryption. Onboarding is passkey-first (Face ID / fingerprint) — no wallet or seed phrase is required to join, contribute, or recall — and reputation is keyed to the passkey identity. A Cosmos wallet is an optional later upgrade, required only to claim accrued VIBE or to hold a leader/moderator role.
- **Economics.** A single token, VIBE, on a 32-year fixed emission schedule (1B supply). Contributor rewards accrue per **approved memory**, not per serve. *Alpha status: emissions are computed and accrued as chain state, but disbursement/minting is not yet wired.* Serve/denial attribution is kept on-chain and public but is a **social signal only** — it drives profiles and badges and does not trigger payout.
- **Reputation & badges.** The `x/reputation` module keeps on-chain contribution/serve aggregates. Three badge families — serve-milestone, rarity-tier, and contribution-volume — are scoped per-org (no cross-org leaderboard) and are strictly non-economic. Badges are computed at read time by the forkable social-graph client; there is no on-chain badge entity yet (rarity-tier semantics are still design-stage).

---

## Repositories

### ⛓️ Chain & economics
| Repository | Stack | Description |
| --- | --- | --- |
| [**wevibe-chain**](https://github.com/WeVibe-Network/wevibe-chain) | Go · Cosmos SDK + CometBFT | Sovereign appchain and source of truth. Modules: `x/org`, `x/memory` (Earned-Trust decay), `x/serve`, `x/emissions`, `x/bandwidth`, `x/reputation`, `x/attestation`. Exposes RPC `:26657`, gRPC `:9090`, REST `:1317`. |
| [**wevibe-faucet**](https://github.com/WeVibe-Network/wevibe-faucet) | Go | Standalone testnet VIBE gas (`uvibe`) faucet for bootstrapping new wallets. |

### 🖥️ Backend & web
| Repository | Stack | Description |
| --- | --- | --- |
| [**wevibe-server**](https://github.com/WeVibe-Network/wevibe-server) | Go · Next.js | Deployment umbrella: `wevibe-hub` (Go API on `:4440`, fronting PostgreSQL + Qdrant + chain gRPC + the Umbral sidecar), `wevibe-dashboard` (Next.js moderation/org UI that broadcasts wallet-signed chain txs via cosmjs), and `wevibe-infra` (reverse proxy + deploy config). |
| [**wevibe-social-graph**](https://github.com/WeVibe-Network/wevibe-social-graph) | Go · SQLite | Forkable, self-hostable display client that reads chain state over REST/RPC and serves public contributor/org profiles and badges. |

### 💻 Local client
| Repository | Stack | Description |
| --- | --- | --- |
| [**wevibe-mcp**](https://github.com/WeVibe-Network/wevibe-mcp) | TypeScript · Node (ESM) | Local MCP + HTTP service for recall, PRE decryption, guard scanning, the approval gate, context injection, extraction, and identity/keystore management. |
| [**wevibe-opencode-plugin**](https://github.com/WeVibe-Network/wevibe-opencode-plugin) | TypeScript | OpenCode editor integration; pulls recall candidates from local `wevibe-mcp` over loopback, drives the human review queue, and injects only approved memory. |

### 🔐 Cryptography & security
| Repository | Stack | Description |
| --- | --- | --- |
| [**wevibe-sdk**](https://github.com/WeVibe-Network/wevibe-sdk) | Rust + WASM | Shared cryptography SDK — Ed25519/X25519 keys, AES-256-GCM, HKDF, BIP39 — with WASM bindings vendored into the dashboard. |
| [**wevibe-umbral**](https://github.com/WeVibe-Network/wevibe-umbral) | Rust (gRPC) | Umbral proxy re-encryption sidecar; re-encrypts a wrapped DEK from the org/epoch key to a member key without accessing plaintext. Isolated as the GPL-3.0 boundary. |
| [**wevibe-guard**](https://github.com/WeVibe-Network/wevibe-guard) | Rust (YARA-X) | Advisory prompt-injection, credential, and exfiltration scanner for candidate memories and agent inputs. |

### 📚 Contracts, docs & tooling
| Repository | Stack | Description |
| --- | --- | --- |
| [**wevibe-protocol**](https://github.com/WeVibe-Network/wevibe-protocol) | OpenAPI · TypeScript | Cross-component API contract, test vectors, generated bindings, and a conformance harness. |
| [**wevibe-docs**](https://github.com/WeVibe-Network/wevibe-docs) | Markdown | Canonical architecture, security model, key management, runbooks, and quickstarts. |
| [**wevibe-meta**](https://github.com/WeVibe-Network/wevibe-meta) | Make · Shell | Multi-repo developer orchestration — Docker full-stack (`make docker-up`, `make dogfood`, `make proto-gen`), host helpers, and end-to-end integration tests. |

---

## Get started

- 📖 **Read the docs:** [wevibe-docs](https://github.com/WeVibe-Network/wevibe-docs) — start with `WHITEPAPER.md` and `TOPOLOGY.md`
- 🧪 **Run the stack locally:** [wevibe-docs/SELF-HOSTING.md](https://github.com/WeVibe-Network/wevibe-docs/blob/main/SELF-HOSTING.md) (or `make docker-up` from [wevibe-meta](https://github.com/WeVibe-Network/wevibe-meta))
- 🛠️ **Set up the dev workspace:** [wevibe-meta](https://github.com/WeVibe-Network/wevibe-meta)

## Community

- 🐦 X / Twitter: [@WeVibe_Network](https://x.com/WeVibe_Network)

<div align="center">
<br/>
<sub>Encrypted · on-chain · human-gated · forkable — built for vibe coders.</sub>
</div>
