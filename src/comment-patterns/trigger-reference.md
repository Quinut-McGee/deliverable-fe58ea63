# Comment-Trigger Reference for GitHub Copilot

Complete reference for comment prefixes that trigger NEAR-specific code completions in GitHub Copilot.

---

## Trigger Prefixes

### `// NEAR:` — Direct Code Generation

The primary trigger. Use this to tell Copilot exactly what NEAR code to generate.

| Trigger | Expected Completion |
|---------|-------------------|
| `// NEAR: NFT contract with mint and transfer` | Full NEP-171 contract scaffold |
| `// NEAR: fungible token with storage registration` | NEP-141 + NEP-145 contract |
| `// NEAR: cross-contract call with callback` | Promise chain with `#[private]` callback |
| `// NEAR: staking pool with epoch-based unstake` | Staking contract with delay logic |
| `// NEAR: connect wallet using Wallet Selector` | Wallet Selector setup with modal |
| `// NEAR: call view method on contract` | JSON RPC view call function |
| `// NEAR: deploy contract to testnet` | Deploy + init script |
| `// NEAR: ft_transfer with 1 yoctoNEAR deposit` | NEP-141 compliant transfer |
| `// NEAR: enumerate NFTs for owner with pagination` | `nft_tokens_for_owner` implementation |
| `// NEAR: AMM swap pool with constant product` | DeFi swap contract |

### `// TODO:` — Implementation Tasks

Standard `TODO` comments. Copilot recognizes these as implementation placeholders and fills them in.

| Trigger | Expected Completion |
|---------|-------------------|
| `// TODO: implement NEP-171 nft_transfer` | Transfer with approval check + event log |
| `// TODO: add storage_deposit for FT registration` | NEP-145 storage management |
| `// TODO: add callback to handle cross-contract result` | `#[private]` callback with `PromiseResult` match |
| `// TODO: implement ft_resolve_transfer refund logic` | Refund calculation from `ft_on_transfer` |
| `// TODO: validate caller is contract owner` | `assert_eq!(env::predecessor_account_id(), self.owner_id)` |
| `// TODO: calculate royalty payouts for NFT sale` | NEP-199 payout distribution |
| `// TODO: add wallet connection with error handling` | Wallet Selector try/catch setup |
| `// TODO: paginate through all NFTs` | Loop with `from_index` + `limit` |

### `/// @dev` — Developer Documentation + Code Hints

Rust doc-comment style. Copilot treats these as function-level context that influences the implementation below.

| Trigger | Expected Completion |
|---------|-------------------|
| `/// @dev NEP-171 standard NFT transfer` | Compliant transfer with memo + event |
| `/// @dev NEP-141 fungible token with storage` | FT contract with registration |
| `/// @dev Promise API — sequential chain` | `.then()` chain with callbacks |
| `/// @dev Promise API — parallel execution` | `.and()` with multi-result callback |
| `/// @dev Gas budget: 30 TGas for ft_transfer_call` | Proper gas constants |
| `/// @dev 1 yoctoNEAR deposit required for security` | Payable with deposit assertion |
| `/// @dev Callback: #[private] — only callable by self` | Private callback pattern |
| `/// @dev Storage: 0.00125 NEAR per FT account` | Storage cost constants |

### `// NEAR:` Variants for Specific Contexts

#### Rust Smart Contracts
```rust
// NEAR: init contract with owner
// NEAR: payable method with storage refund
// NEAR: private callback for promise result
// NEAR: event log for NEP-141 ft_transfer
// NEAR: panic if caller is not owner
// NEAR: storage key enum for collections
// NEAR: upgrade contract with state migration
```

#### TypeScript Frontend
```typescript
// NEAR: setup Wallet Selector with MyNearWallet
// NEAR: call view method via JSON RPC provider
// NEAR: sign and send transaction via wallet
// NEAR: parse NEAR amount to yoctoNEAR
// NEAR: format yoctoNEAR to human-readable NEAR
// NEAR: React hook for wallet state management
// NEAR: batch transaction with multiple actions
```

#### TypeScript Contract (near-sdk-js)
```typescript
// NEAR: NearBindgen contract class with init
// NEAR: view method — no state mutation
// NEAR: call method — requires gas and deposit
// NEAR: cross-contract call with promise
// NEAR: LookupMap for key-value storage
```

---

## Best Practices

### 1. Be Specific
```rust
// Bad — too vague:
// NEAR: token contract

// Good — specific standard and features:
// NEAR: NEP-141 fungible token with storage registration and ft_transfer_call
```

### 2. Include the Standard Number
```rust
// Good:
// NEAR: NEP-171 NFT transfer with approval ID check
// NEAR: NEP-145 storage deposit management
// NEAR: NEP-199 royalty payout calculation
```

### 3. Chain Triggers for Complex Features
```rust
// NEAR: NFT contract state with collections
// ... generated struct ...

// NEAR: init function for NFT contract with metadata
// ... generated init ...

// NEAR: NFT mint with storage deposit refund
// ... generated mint ...
```

### 4. Use `@dev` for Context, `NEAR:` for Generation
```rust
/// @dev This function handles the callback from ft_transfer_call.
/// @dev It checks if the receiver used all tokens or returned some.
/// @dev Unused tokens are refunded to the sender.
// NEAR: ft_resolve_transfer callback with refund logic
```

### 5. Open Training Examples as Copilot Context
Keep relevant training example files open in your editor tabs. Copilot uses open files as context:
- Working on NFTs → open `training-examples/nft-enumeration.md`
- Working on FTs → open `training-examples/ft-transfers.md`
- Working on callbacks → open `training-examples/callback-handling.md`

---

## Quick Reference Card

| Prefix | Use For | Example |
|--------|---------|---------|
| `// NEAR:` | Generate code | `// NEAR: NFT mint with royalties` |
| `// TODO:` | Fill implementation | `// TODO: add storage refund` |
| `/// @dev` | Provide context | `/// @dev NEP-171 compliant transfer` |
| `// NEAR: NEP-XXX` | Standard-specific | `// NEAR: NEP-145 storage deposit` |
