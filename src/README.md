# GitHub Copilot — NEAR Protocol Prompt Collection

Production-ready prompt templates, comment-trigger patterns, and training examples that make GitHub Copilot generate accurate NEAR Protocol code.

## What's Inside

| Directory | Purpose |
|-----------|---------|
| `prompts/rust/` | Rust smart contract prompts (`near-sdk` v5.x) |
| `prompts/typescript/` | TypeScript frontend & contract prompts (`near-api-js`, `near-sdk-js`) |
| `comment-patterns/` | Comment prefixes that trigger NEAR-specific completions |
| `training-examples/` | Complete, working code snippets for Copilot context |

## Quick Start

### 1. Add Copilot Instructions to Your Repo

Copy `comment-patterns/copilot-instructions.md` to `.github/copilot-instructions.md` in your repository:

```bash
mkdir -p .github
cp comment-patterns/copilot-instructions.md .github/copilot-instructions.md
```

This tells Copilot about NEAR-specific patterns whenever it generates code in your repo.

### 2. Use Comment Triggers

Type a trigger comment and let Copilot complete:

```rust
// NEAR: NFT mint function with royalties
```

```typescript
// NEAR: connect wallet and call contract view method
```

### 3. Paste Prompt Templates

Open a prompt file (e.g., `prompts/rust/nft-contract.md`), copy a prompt block, and paste it as a comment above where you want code generated.

### 4. Add Training Examples as Context

Open a training example file alongside your working file. Copilot uses open tabs as context, so having `training-examples/ft-transfers.md` open improves FT-related completions.

## Supported Use Cases

### Smart Contracts (Rust / `near-sdk` v5.x)
- **NFT**: Minting, enumeration, approval management, royalty payouts
- **Fungible Tokens**: Registration, transfers, storage deposits
- **Cross-Contract Calls**: Promise API, callbacks, error handling
- **DeFi**: Token swaps, staking pools, vaults, AMM patterns

### Frontend & Tooling (TypeScript)
- **Contract Deployment**: Deploy, initialize, and upgrade contracts
- **Frontend Integration**: Wallet connection, view/call methods, transaction signing
- **FT Operations**: Transfer flows, balance checks, storage management
- **NFT Operations**: Mint, transfer, enumerate, display metadata

## File Organization

```
prompts/
  rust/
    nft-contract.md          — NFT minting, enumeration, approval prompts
    ft-contract.md           — FT implementation prompts
    cross-contract.md        — Cross-contract call & Promise API prompts
    defi-patterns.md         — DeFi patterns (swaps, staking, vaults)
  typescript/
    contract-deployment.md   — Contract deploy & init prompts
    frontend-integration.md  — Wallet connect, view/call methods
    ft-operations.md         — FT transfer, balance check prompts
    nft-operations.md        — NFT mint, transfer, enumerate prompts
comment-patterns/
    trigger-reference.md     — Complete trigger prefix reference
    copilot-instructions.md  — Drop-in .github/copilot-instructions.md
training-examples/
    account-creation.md      — Account creation & key management
    ft-transfers.md          — FT transfer flow examples
    nft-enumeration.md       — NFT enumeration & metadata examples
    callback-handling.md     — Promise callbacks & error handling
    cross-contract-calls.md  — Cross-contract call patterns
```

## NEAR SDK Versions

- **Rust**: `near-sdk` v5.x (macro-based: `#[near(contract_state)]`, `#[near]`)
- **TypeScript**: `near-api-js` v4.x / `near-sdk-js` v2.x
- **CLI**: `near-cli-rs` v0.17+

## Contributing

To add new prompts:
1. Follow the existing file format (title, description, annotated code blocks)
2. Use the comment-trigger prefixes documented in `comment-patterns/trigger-reference.md`
3. Include complete, compilable/runnable code — Copilot learns better from working examples
4. Tag each block with the SDK version it targets

## License

MIT — use freely in any NEAR project.
