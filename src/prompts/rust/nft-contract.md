# NFT Contract Prompts — Rust (`near-sdk` v5.x)

Copilot-optimized prompts for building NEP-171/NEP-177/NEP-178 compliant NFT contracts.

---

## 1. Basic NFT Contract Scaffold

```rust
// NEAR: NFT contract with mint, transfer, and enumeration (NEP-171, NEP-177, NEP-178)
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::{LazyOption, LookupMap, UnorderedMap, UnorderedSet};
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey, PanicOnDefault, Promise, NearToken};

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    TokensPerOwner,
    TokensPerOwnerInner { account_id_hash: Vec<u8> },
    TokensById,
    TokenMetadataById,
    ContractMetadata,
}

#[derive(BorshDeserialize, BorshSerialize, near_sdk::serde::Serialize, near_sdk::serde::Deserialize, Clone)]
#[borsh(crate = "near_sdk::borsh")]
#[serde(crate = "near_sdk::serde")]
pub struct TokenMetadata {
    pub title: Option<String>,
    pub description: Option<String>,
    pub media: Option<String>,
    pub media_hash: Option<String>,
    pub copies: Option<u64>,
    pub issued_at: Option<String>,
    pub expires_at: Option<String>,
    pub starts_at: Option<String>,
    pub updated_at: Option<String>,
    pub extra: Option<String>,
    pub reference: Option<String>,
    pub reference_hash: Option<String>,
}

#[derive(BorshDeserialize, BorshSerialize, near_sdk::serde::Serialize, near_sdk::serde::Deserialize)]
#[borsh(crate = "near_sdk::borsh")]
#[serde(crate = "near_sdk::serde")]
pub struct Token {
    pub owner_id: AccountId,
    pub metadata: TokenMetadata,
    pub approved_account_ids: std::collections::HashMap<AccountId, u64>,
}

#[near(contract_state)]
#[derive(PanicOnDefault)]
pub struct NftContract {
    pub owner_id: AccountId,
    pub tokens_per_owner: LookupMap<AccountId, UnorderedSet<String>>,
    pub tokens_by_id: UnorderedMap<String, Token>,
    pub token_metadata_by_id: UnorderedMap<String, TokenMetadata>,
    pub contract_metadata: LazyOption<NFTContractMetadata>,
    pub next_token_id: u64,
}

#[derive(BorshDeserialize, BorshSerialize, near_sdk::serde::Serialize, near_sdk::serde::Deserialize, Clone)]
#[borsh(crate = "near_sdk::borsh")]
#[serde(crate = "near_sdk::serde")]
pub struct NFTContractMetadata {
    pub spec: String,
    pub name: String,
    pub symbol: String,
    pub icon: Option<String>,
    pub base_uri: Option<String>,
    pub reference: Option<String>,
    pub reference_hash: Option<String>,
}

#[near]
impl NftContract {
    #[init]
    pub fn new(owner_id: AccountId, metadata: NFTContractMetadata) -> Self {
        Self {
            owner_id,
            tokens_per_owner: LookupMap::new(StorageKey::TokensPerOwner),
            tokens_by_id: UnorderedMap::new(StorageKey::TokensById),
            token_metadata_by_id: UnorderedMap::new(StorageKey::TokenMetadataById),
            contract_metadata: LazyOption::new(StorageKey::ContractMetadata, Some(&metadata)),
            next_token_id: 0,
        }
    }
}
```

---

## 2. NFT Minting with Storage Deposit

```rust
// NEAR: NFT mint function requiring storage deposit, auto-incrementing token ID
#[near]
impl NftContract {
    #[payable]
    pub fn nft_mint(&mut self, metadata: TokenMetadata, receiver_id: AccountId) -> Token {
        let initial_storage = env::storage_usage();

        let token_id = self.next_token_id.to_string();
        self.next_token_id += 1;

        let token = Token {
            owner_id: receiver_id.clone(),
            metadata: metadata.clone(),
            approved_account_ids: std::collections::HashMap::new(),
        };

        // Insert token
        assert!(
            self.tokens_by_id.insert(&token_id, &token).is_none(),
            "Token already exists"
        );
        self.token_metadata_by_id.insert(&token_id, &metadata);

        // Add to owner's set
        let mut token_set = self
            .tokens_per_owner
            .get(&receiver_id)
            .unwrap_or_else(|| {
                UnorderedSet::new(StorageKey::TokensPerOwnerInner {
                    account_id_hash: env::sha256(receiver_id.as_bytes()),
                })
            });
        token_set.insert(&token_id);
        self.tokens_per_owner.insert(&receiver_id, &token_set);

        // Refund excess storage deposit
        let storage_used = env::storage_usage() - initial_storage;
        let required_deposit = NearToken::from_yoctonear(u128::from(storage_used) * env::storage_byte_cost().as_yoctonear());
        let attached = env::attached_deposit();
        assert!(
            attached >= required_deposit,
            "Insufficient deposit: {} required, {} attached",
            required_deposit, attached
        );
        let refund = attached.saturating_sub(required_deposit);
        if refund > NearToken::from_yoctonear(1) {
            Promise::new(env::predecessor_account_id()).transfer(refund);
        }

        token
    }
}
```

---

## 3. NFT Enumeration (NEP-181)

```rust
// NEAR: NFT enumeration methods — nft_total_supply, nft_tokens, nft_supply_for_owner, nft_tokens_for_owner
#[near]
impl NftContract {
    /// Total number of tokens minted
    pub fn nft_total_supply(&self) -> U128 {
        U128(self.tokens_by_id.len() as u128)
    }

    /// Paginated list of all tokens
    pub fn nft_tokens(&self, from_index: Option<U128>, limit: Option<u64>) -> Vec<Token> {
        let start = from_index.map(|i| i.0 as usize).unwrap_or(0);
        let limit = limit.unwrap_or(50) as usize;

        self.tokens_by_id
            .iter()
            .skip(start)
            .take(limit)
            .map(|(_id, token)| token)
            .collect()
    }

    /// Number of tokens owned by a given account
    pub fn nft_supply_for_owner(&self, account_id: AccountId) -> U128 {
        let token_set = self.tokens_per_owner.get(&account_id);
        match token_set {
            Some(set) => U128(set.len() as u128),
            None => U128(0),
        }
    }

    /// Paginated list of tokens for a specific owner
    pub fn nft_tokens_for_owner(
        &self,
        account_id: AccountId,
        from_index: Option<U128>,
        limit: Option<u64>,
    ) -> Vec<Token> {
        let token_set = self.tokens_per_owner.get(&account_id);
        let tokens = match token_set {
            Some(set) => set,
            None => return vec![],
        };

        let start = from_index.map(|i| i.0 as usize).unwrap_or(0);
        let limit = limit.unwrap_or(50) as usize;

        tokens
            .iter()
            .skip(start)
            .take(limit)
            .filter_map(|token_id| self.tokens_by_id.get(&token_id))
            .collect()
    }
}
```

---

## 4. NFT Approval Management (NEP-178)

```rust
// NEAR: NFT approval — nft_approve, nft_revoke, nft_is_approved
#[near]
impl NftContract {
    /// Approve an account to transfer a specific token on behalf of the owner.
    #[payable]
    pub fn nft_approve(&mut self, token_id: String, account_id: AccountId, msg: Option<String>) -> Option<Promise> {
        let deposit = env::attached_deposit();
        assert!(deposit >= NearToken::from_yoctonear(1), "Requires at least 1 yoctoNEAR");

        let mut token = self.tokens_by_id.get(&token_id).expect("Token not found");
        assert_eq!(
            env::predecessor_account_id(),
            token.owner_id,
            "Only token owner can approve"
        );

        let approval_id = token.approved_account_ids.len() as u64;
        token.approved_account_ids.insert(account_id.clone(), approval_id);
        self.tokens_by_id.insert(&token_id, &token);

        // If msg is provided, do a cross-contract call to the approved account
        msg.map(|m| {
            Promise::new(account_id).function_call(
                "nft_on_approve".to_string(),
                near_sdk::serde_json::json!({
                    "token_id": token_id,
                    "owner_id": token.owner_id,
                    "approval_id": approval_id,
                    "msg": m,
                })
                .to_string()
                .into_bytes(),
                NearToken::from_near(0),
                near_sdk::Gas::from_tgas(25),
            )
        })
    }

    /// Revoke approval for a specific account on a token.
    #[payable]
    pub fn nft_revoke(&mut self, token_id: String, account_id: AccountId) {
        assert_eq!(
            env::attached_deposit(),
            NearToken::from_yoctonear(1),
            "Requires exactly 1 yoctoNEAR"
        );

        let mut token = self.tokens_by_id.get(&token_id).expect("Token not found");
        assert_eq!(
            env::predecessor_account_id(),
            token.owner_id,
            "Only token owner can revoke"
        );

        token.approved_account_ids.remove(&account_id);
        self.tokens_by_id.insert(&token_id, &token);
    }

    /// Check if an account is approved for a token.
    pub fn nft_is_approved(
        &self,
        token_id: String,
        approved_account_id: AccountId,
        approval_id: Option<u64>,
    ) -> bool {
        let token = self.tokens_by_id.get(&token_id).expect("Token not found");
        match token.approved_account_ids.get(&approved_account_id) {
            Some(&id) => match approval_id {
                Some(expected) => id == expected,
                None => true,
            },
            None => false,
        }
    }
}
```

---

## 5. NFT Transfer with Royalties (NEP-199)

```rust
// NEAR: NFT transfer with royalty payout calculation
use std::collections::HashMap;

#[derive(near_sdk::serde::Serialize, near_sdk::serde::Deserialize)]
#[serde(crate = "near_sdk::serde")]
pub struct Payout {
    pub payout: HashMap<AccountId, U128>,
}

#[near]
impl NftContract {
    /// Calculate royalty payouts for a given token sale price.
    pub fn nft_payout(&self, token_id: String, balance: U128, max_len_payout: Option<u32>) -> Payout {
        let token = self.tokens_by_id.get(&token_id).expect("Token not found");
        let max_len = max_len_payout.unwrap_or(10) as usize;

        // Example: 5% to original creator, rest to current owner
        let creator_royalty = balance.0 / 20; // 5%
        let owner_amount = balance.0 - creator_royalty;

        let mut payout_map = HashMap::new();
        payout_map.insert(self.owner_id.clone(), U128(creator_royalty));
        payout_map.insert(token.owner_id.clone(), U128(owner_amount));

        assert!(payout_map.len() <= max_len, "Too many payouts");

        Payout { payout: payout_map }
    }

    /// Transfer a token, returning the royalty payout.
    #[payable]
    pub fn nft_transfer_payout(
        &mut self,
        receiver_id: AccountId,
        token_id: String,
        approval_id: Option<u64>,
        memo: Option<String>,
        balance: U128,
        max_len_payout: Option<u32>,
    ) -> Payout {
        let payout = self.nft_payout(token_id.clone(), balance, max_len_payout);
        self.nft_transfer(receiver_id, token_id, approval_id, memo);
        payout
    }

    /// Core NFT transfer (NEP-171).
    #[payable]
    pub fn nft_transfer(
        &mut self,
        receiver_id: AccountId,
        token_id: String,
        approval_id: Option<u64>,
        memo: Option<String>,
    ) {
        assert_eq!(
            env::attached_deposit(),
            NearToken::from_yoctonear(1),
            "Requires exactly 1 yoctoNEAR"
        );

        let mut token = self.tokens_by_id.get(&token_id).expect("Token not found");
        let sender_id = env::predecessor_account_id();

        // Verify sender is owner or approved
        if sender_id != token.owner_id {
            match token.approved_account_ids.get(&sender_id) {
                Some(&id) => {
                    if let Some(expected) = approval_id {
                        assert_eq!(id, expected, "Approval ID mismatch");
                    }
                }
                None => panic!("Sender not approved"),
            }
        }

        // Remove from old owner
        let mut old_set = self.tokens_per_owner.get(&token.owner_id).unwrap();
        old_set.remove(&token_id);
        if old_set.is_empty() {
            self.tokens_per_owner.remove(&token.owner_id);
        } else {
            self.tokens_per_owner.insert(&token.owner_id, &old_set);
        }

        // Add to new owner
        let mut new_set = self
            .tokens_per_owner
            .get(&receiver_id)
            .unwrap_or_else(|| {
                UnorderedSet::new(StorageKey::TokensPerOwnerInner {
                    account_id_hash: env::sha256(receiver_id.as_bytes()),
                })
            });
        new_set.insert(&token_id);
        self.tokens_per_owner.insert(&receiver_id, &new_set);

        // Update token owner, clear approvals
        token.owner_id = receiver_id.clone();
        token.approved_account_ids.clear();
        self.tokens_by_id.insert(&token_id, &token);

        if let Some(m) = memo {
            env::log_str(&format!("Memo: {}", m));
        }
    }
}
```

---

## Comment Triggers for NFT Development

Use these in your code to get Copilot NFT completions:

```rust
// NEAR: NFT mint function with metadata and storage deposit
// NEAR: enumerate all tokens for owner with pagination
// NEAR: approve marketplace to transfer NFT
// NEAR: royalty payout calculation for NFT sale
// TODO: implement NEP-171 nft_transfer with approval check
// TODO: add nft_tokens_for_owner with pagination support
/// @dev NEP-178 approval management for marketplace integration
/// @dev NEP-199 royalty standard — calculate payouts on sale
```
