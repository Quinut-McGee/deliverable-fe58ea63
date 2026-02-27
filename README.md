# Deliverable: GitHub Copilot — NEAR Protocol Prompt Collection

## Summary

A complete, production-ready prompt library that makes GitHub Copilot generate accurate NEAR Protocol code. Includes Rust smart contract prompts (near-sdk v5.x), TypeScript frontend integration prompts (near-api-js, Wallet Selector), comment-trigger patterns, and annotated training examples — organized by use case (NFT, FT, DeFi, cross-contract).

## Files (16 total)

### Root
- **README.md** — Overview, quick-start guide, structure reference

### Rust Smart Contract Prompts (`prompts/rust/`)
- **nft-contract.md** — NFT scaffold, minting with storage deposit, enumeration (NEP-181), approval management (NEP-178), transfer with royalties (NEP-199)
- **ft-contract.md** — FT scaffold, storage registration (NEP-145), ft_transfer & ft_transfer_call (NEP-141), internal transfer with event logging, ft_resolve_transfer callback
- **cross-contract.md** — Basic cross-contract call with callback, chained sequential promises, parallel promises (Promise::and), calls with attached NEAR, gas estimation guide
- **defi-patterns.md** — AMM swap pool (constant-product), swap execution via ft_on_transfer, staking pool with epoch delay, vault pattern (deposit/withdraw with shares)

### TypeScript Prompts (`prompts/typescript/`)
- **contract-deployment.md** — Deploy with near-api-js, deploy with near-cli-rs, create sub-account + deploy, upgrade with state migration, batch deploy
- **frontend-integration.md** — Wallet Selector setup, view method calls (no wallet), state-changing calls, React hook for NEAR wallet, account balance display
- **ft-operations.md** — Check FT balance, get FT metadata, storage deposit before transfer, FT transfer, ft_transfer_call, list FT holdings
- **nft-operations.md** — Mint NFT, transfer NFT, enumerate NFTs for owner, single NFT details, React NFT gallery component, marketplace approval

### Comment Patterns (`comment-patterns/`)
- **trigger-reference.md** — Complete reference for `// NEAR:`, `// TODO:`, `/// @dev` triggers with expected completions, best practices, quick reference card
- **copilot-instructions.md** — Drop-in `.github/copilot-instructions.md` template: project context, NEP standards, key patterns, gas allocation, event logging, do/don't rules

### Training Examples (`training-examples/`)
- **account-creation.md** — Named account creation, implicit accounts, access key management (full-access, function-call), key rotation, contract-level account factory
- **ft-transfers.md** — Complete FT transfer flow with registration, ft_transfer_call to DeFi pools, batch transfers, wNEAR wrap/unwrap, contract-to-contract FT transfer
- **nft-enumeration.md** — Enumerate all NFTs, get NFTs for owner, fetch/resolve metadata + IPFS, collection summary, Rust enumeration implementation (NEP-181)
- **callback-handling.md** — Basic callback, rollback on failure, multiple parallel results, ft_resolve_transfer standard, error handling patterns (5 variants), TypeScript transaction result parsing
- **cross-contract-calls.md** — View call from contract, multi-step chain (register → transfer → mint), TypeScript cross-contract calls, batch actions, factory pattern (deploy child contracts)

## Standards Covered
- NEP-141 (Fungible Token Core)
- NEP-145 (Storage Management)
- NEP-148 (FT Metadata)
- NEP-171 (NFT Core)
- NEP-177 (NFT Metadata)
- NEP-178 (NFT Approval)
- NEP-181 (NFT Enumeration)
- NEP-199 (NFT Royalties)

## SDK Versions
- `near-sdk` v5.x (Rust, macro-based)
- `near-api-js` v4.x (TypeScript)
- `@near-wallet-selector/core` (wallet integration)
