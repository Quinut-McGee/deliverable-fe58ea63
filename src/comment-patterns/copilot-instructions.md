# GitHub Copilot Instructions for NEAR Protocol Projects

> Drop this file into `.github/copilot-instructions.md` in any NEAR repository.
> Copilot reads it automatically and uses it as context for all suggestions.

---

## Project Context

This is a NEAR Protocol project. When generating code, follow these conventions:

### Smart Contract Language
- **Rust** using `near-sdk` v5.x with modern macro syntax
- Use `#[near(contract_state)]` instead of the deprecated `#[near_bindgen]`
- Use `#[near]` on `impl` blocks
- Use `NearToken` type for token amounts (not raw u128)
- Use `Gas::from_tgas()` for gas amounts

### Frontend Language
- **TypeScript** with `near-api-js` for RPC calls
- **Wallet Selector** (`@near-wallet-selector/core`) for wallet connections
- Use `providers.JsonRpcProvider` for view calls (no wallet needed)

### NEP Standards
When implementing token contracts, follow these standards exactly:
- **NEP-141**: Fungible Token (ft_transfer, ft_transfer_call, ft_balance_of)
- **NEP-145**: Storage Management (storage_deposit, storage_withdraw, storage_balance_of)
- **NEP-148**: FT Metadata (ft_metadata)
- **NEP-171**: NFT Core (nft_transfer, nft_transfer_call, nft_token)
- **NEP-177**: NFT Metadata (nft_metadata, TokenMetadata struct)
- **NEP-178**: NFT Approval (nft_approve, nft_revoke, nft_is_approved)
- **NEP-181**: NFT Enumeration (nft_total_supply, nft_tokens, nft_tokens_for_owner)
- **NEP-199**: NFT Royalties (nft_payout, nft_transfer_payout)

### Key Patterns

#### Storage Keys
Always use a `BorshStorageKey` enum for collection prefixes:
```rust
#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    Accounts,
    TokensById,
    // ...
}
```

#### Payable Methods
State-changing token methods require exactly 1 yoctoNEAR:
```rust
#[payable]
pub fn ft_transfer(&mut self, receiver_id: AccountId, amount: U128, memo: Option<String>) {
    assert_eq!(env::attached_deposit(), NearToken::from_yoctonear(1));
    // ...
}
```

#### Callbacks
Cross-contract callbacks must be `#[private]`:
```rust
#[private]
pub fn on_transfer_complete(&mut self, /* ... */) {
    match env::promise_result(0) {
        PromiseResult::Successful(data) => { /* ... */ }
        PromiseResult::Failed => { /* ... */ }
    }
}
```

#### Gas Allocation
- Simple view call: 5 TGas
- State write: 10 TGas
- ft_transfer: 15 TGas
- ft_transfer_call: 30-50 TGas
- Complex callback chain: up to 100 TGas
- Maximum per transaction: 300 TGas

#### Event Logging
Use NEP standard event format:
```rust
env::log_str(&format!(
    "EVENT_JSON:{{\"standard\":\"nep141\",\"version\":\"1.0.0\",\"event\":\"ft_transfer\",\"data\":[{{\"old_owner_id\":\"{}\",\"new_owner_id\":\"{}\",\"amount\":\"{}\"}}]}}",
    sender, receiver, amount
));
```

### Comment Triggers
This project uses these comment prefixes for code generation:
- `// NEAR:` — Generate NEAR-specific code
- `// TODO:` — Fill in implementation
- `/// @dev` — Developer context for the function below

### Network Configuration
- **Testnet RPC**: `https://rpc.testnet.near.org`
- **Mainnet RPC**: `https://rpc.mainnet.near.org`
- **Explorer**: `https://nearblocks.io` (mainnet), `https://testnet.nearblocks.io` (testnet)

### Do NOT
- Use deprecated `near_bindgen` macro — use `#[near(contract_state)]` and `#[near]`
- Use `env::storage_byte_cost()` without converting to `NearToken`
- Forget `#[payable]` on methods that require attached deposit
- Use `u128` directly for public API amounts — use `U128` from `near_sdk::json_types`
- Forget to register receiver with `storage_deposit` before `ft_transfer`
- Exceed 300 TGas total per transaction
