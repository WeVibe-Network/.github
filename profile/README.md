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

**WeVibe turns the daily problem-solving exhaust of AI coding sessions into public, verifiable reputation — and into shared memory that makes the next session smarter.**

You install a coding-agent plugin, contribute what actually worked in real sessions, and your public profile and badges grow from real on-chain events. Domain experts run **organizations** as curated, encrypted memory collections you can join. Every memory passes a **mandatory human approval gate** before it can enter an agent's context.

WeVibe is a **protocol, not a platform** — open, auditable, forkable, and non-custodial by design:

- 🔐 **Encrypted & private** — the hub serves ciphertext; decryption, sanitization, and injection happen locally on your machine. Operators never see your plaintext memory.
- 🧠 **Human-gated memory** — nothing reaches an agent without an explicit human approval step.
- 🏅 **On-chain reputation** — contribution and serve activity build public, per-org reputation and collectible badges. Serve attribution is a social signal, never an economic primitive.
- ⛓️ **Sovereign appchain** — a Cosmos SDK + CometBFT chain anchors provenance, membership, attribution, and economics.
- 🪪 **Passkey-first identity** — wallet-optional; progressive custody.

> **Alpha / testnet.** WeVibe is under active development. Interfaces and economics will change before mainnet.

---

## How it works

```
 Coding agent ──► wevibe-mcp (local) ──► human approval gate ──► agent context
      │              encrypt / decrypt / sanitize (local)
      ▼
 wevibe-server (hub) ──► Qdrant + Umbral re-encryption    (serves ciphertext only)
      │
      ▼
 wevibe-chain  ──►  source of truth: memory provenance, membership, attestations, VIBE economics
      │
      ▼
 wevibe-social-graph  ──►  public profiles, reputation, and badges (read-time, forkable)
```

---

## Repositories

### ⛓️ Chain & economics
| Repository | Description |
| --- | --- |
| [**wevibe-chain**](https://github.com/WeVibe-Network/wevibe-chain) | Sovereign Cosmos SDK + CometBFT appchain — the network's source of truth |
| [**wevibe-faucet**](https://github.com/WeVibe-Network/wevibe-faucet) | Testnet VIBE gas faucet |

### 🖥️ Backend & web
| Repository | Description |
| --- | --- |
| [**wevibe-server**](https://github.com/WeVibe-Network/wevibe-server) | Hub API, Next.js dashboard, and deployment/infra |
| [**wevibe-social-graph**](https://github.com/WeVibe-Network/wevibe-social-graph) | Forkable public display service for profiles, reputation, and badges |

### 💻 Local client
| Repository | Description |
| --- | --- |
| [**wevibe-mcp**](https://github.com/WeVibe-Network/wevibe-mcp) | Local safety, identity, recall, and human-approval gateway (MCP server) |
| [**wevibe-opencode-plugin**](https://github.com/WeVibe-Network/wevibe-opencode-plugin) | OpenCode editor integration |

### 🔐 Cryptography & security
| Repository | Description |
| --- | --- |
| [**wevibe-sdk**](https://github.com/WeVibe-Network/wevibe-sdk) | Rust + WASM cryptography SDK |
| [**wevibe-umbral**](https://github.com/WeVibe-Network/wevibe-umbral) | Umbral proxy re-encryption sidecar |
| [**wevibe-guard**](https://github.com/WeVibe-Network/wevibe-guard) | Prompt-injection, credential, and exfiltration scanner |

### 📚 Contracts, docs & tooling
| Repository | Description |
| --- | --- |
| [**wevibe-protocol**](https://github.com/WeVibe-Network/wevibe-protocol) | OpenAPI contract, test vectors, and generated bindings |
| [**wevibe-docs**](https://github.com/WeVibe-Network/wevibe-docs) | Architecture, security model, runbooks, and quickstarts |
| [**wevibe-meta**](https://github.com/WeVibe-Network/wevibe-meta) | Multi-repo developer tooling and the local full-stack environment |

---

## Get started

- 📖 **Read the docs:** [wevibe-docs](https://github.com/WeVibe-Network/wevibe-docs) — start with `WHITEPAPER.md` and `TOPOLOGY.md`
- 🧪 **Run the stack locally:** [wevibe-docs/SELF-HOSTING.md](https://github.com/WeVibe-Network/wevibe-docs/blob/main/SELF-HOSTING.md)
- 🛠️ **Set up the dev workspace:** [wevibe-meta](https://github.com/WeVibe-Network/wevibe-meta)

## Community

- 🐦 X / Twitter: [@WeVibe_Network](https://x.com/WeVibe_Network)

<div align="center">
<br/>
<sub>Encrypted · on-chain · human-gated · forkable — built for vibe coders.</sub>
</div>
