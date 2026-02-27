# Fungible Token Contract Prompts — Rust (`near-sdk` v5.x)

Copilot-optimized prompts for building NEP-141/NEP-148 compliant fungible token contracts.

---

## 1. FT Contract Scaffold

```rust
// NEAR: Fungible token contract with NEP-141 transfers and NEP-148 metadata
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::LookupMap;
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey, PanicOnDefault, Promise, NearToken, Gas};

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    Accounts,
}

#[derive(near_sdk::serde::Serialize, near_sdk::serde::Deserialize)]
#[serde(crate = "near_sdk::serde")]
pub struct FungibleTokenMetadata {
    pub spec: String,
    pub name: String,
    pub symbol: String,
    pub icon: Option<String>,
    pub reference: Option<String>,
    pub reference_hash: Option<String>,
    pub decimals: u8,
}

#[near(contract_state)]
#[derive(PanicOnDefault)]
pub struct FtContract {
    pub owner_id: AccountId,
    pub accounts: LookupMap<AccountId, u128>,
    pub total_supply: u128,
    pub metadata: FungibleTokenMetadata,
}

#[near]
impl FtContract {
    #[init]
    pub fn new(owner_id: AccountId, total_supply: U128, metadata: FungibleTokenMetadata) -> Self {
        let mut accounts = LookupMap::new(StorageKey::Accounts);
        accounts.insert(&owner_id, &total_supply.0);

        Self {
            owner_id,
            accounts,
            total_supply: total_supply.0,
            metadata,
        }
    }
}
```

---

## 2. Storage Registration (NEP-145)

```rust
// NEAR: FT storage deposit and registration for NEP-145
const STORAGE_COST_PER_ACCOUNT: NearToken = NearToken::from_millinear(50); // 0.05 NEAR

#[near]
impl FtContract {
    /// Register an account by paying for its storage.
    #[payable]
    pub fn storage_deposit(&mut self, account_id: Option<AccountId>) -> StorageBalance {
        let account_id = account_id.unwrap_or_else(env::predecessor_account_id);
        let deposit = env::attached_deposit();

        if self.accounts.contains_key(&account_id) {
            // Already registered — refund
            if deposit > NearToken::from_yoctonear(0) {
                Promise::new(env::predecessor_account_id()).transfer(deposit);
            }
        } else {
            assert!(
                deposit >= STORAGE_COST_PER_ACCOUNT,
                "Deposit too small. Required: {}",
                STORAGE_COST_PER_ACCOUNT
            );
            self.accounts.insert(&account_id, &0u128);
            let refund = deposit.saturating_sub(STORAGE_COST_PER_ACCOUNT);
            if refund > NearToken::from_yoctonear(0) {
                Promise::new(env::predecessor_account_id()).transfer(refund);
            }
        }

        StorageBalance {
            total: STORAGE_COST_PER_ACCOUNT,
            available: NearToken::from_yoctonear(0),
        }
    }

    /// Check storage balance for an account.
    pub fn storage_balance_of(&self, account_id: AccountId) -> Option<StorageBalance> {
        if self.accounts.contains_key(&account_id) {
            Some(StorageBalance {
                total: STORAGE_COST_PER_ACCOUNT,
                available: NearToken::from_yoctonear(0),
            })
        } else {
            None
        }
    }

    /// Unregister account (withdraw storage deposit). Account balance must be 0.
    #[payable]
    pub fn storage_unregister(&mut self, force: Option<bool>) -> bool {
        assert_eq!(env::attached_deposit(), NearToken::from_yoctonear(1));
        let account_id = env::predecessor_account_id();

        if let Some(balance) = self.accounts.get(&account_id) {
            if balance > 0 && !force.unwrap_or(false) {
                panic!("Account has positive balance; use force=true to burn tokens");
            }
            if balance > 0 {
                self.total_supply -= balance;
            }
            self.accounts.remove(&account_id);
            Promise::new(account_id).transfer(STORAGE_COST_PER_ACCOUNT);
            true
        } else {
            false
        }
    }
}

#[derive(near_sdk::serde::Serialize)]
#[serde(crate = "near_sdk::serde")]
pub struct StorageBalance {
    pub total: NearToken,
    pub available: NearToken,
}
```

---

## 3. FT Transfer (NEP-141)

```rust
// NEAR: ft_transfer and ft_transfer_call with NEP-141 compliance
const GAS_FOR_FT_ON_TRANSFER: Gas = Gas::from_tgas(25);
const GAS_FOR_RESOLVE_TRANSFER: Gas = Gas::from_tgas(10);

#[near]
impl FtContract {
    /// Simple transfer — no cross-contract call.
    #[payable]
    pub fn ft_transfer(&mut self, receiver_id: AccountId, amount: U128, memo: Option<String>) {
        assert_eq!(
            env::attached_deposit(),
            NearToken::from_yoctonear(1),
            "Requires exactly 1 yoctoNEAR for security"
        );
        let sender_id = env::predecessor_account_id();
        self.internal_transfer(&sender_id, &receiver_id, amount.0, memo);
    }

    /// Transfer and call — invokes ft_on_transfer on the receiver contract.
    #[payable]
    pub fn ft_transfer_call(
        &mut self,
        receiver_id: AccountId,
        amount: U128,
        memo: Option<String>,
        msg: String,
    ) -> Promise {
        assert_eq!(
            env::attached_deposit(),
            NearToken::from_yoctonear(1),
            "Requires exactly 1 yoctoNEAR"
        );
        let sender_id = env::predecessor_account_id();
        self.internal_transfer(&sender_id, &receiver_id, amount.0, memo);

        // Call receiver's ft_on_transfer
        Promise::new(receiver_id.clone())
            .function_call(
                "ft_on_transfer".to_string(),
                near_sdk::serde_json::json!({
                    "sender_id": sender_id,
                    "amount": amount,
                    "msg": msg,
                })
                .to_string()
                .into_bytes(),
                NearToken::from_yoctonear(0),
                GAS_FOR_FT_ON_TRANSFER,
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "ft_resolve_transfer".to_string(),
                    near_sdk::serde_json::json!({
                        "sender_id": sender_id,
                        "receiver_id": receiver_id,
                        "amount": amount,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(0),
                    GAS_FOR_RESOLVE_TRANSFER,
                ),
            )
    }

    /// View: get the balance of an account.
    pub fn ft_balance_of(&self, account_id: AccountId) -> U128 {
        U128(self.accounts.get(&account_id).unwrap_or(0))
    }

    /// View: total supply of the token.
    pub fn ft_total_supply(&self) -> U128 {
        U128(self.total_supply)
    }

    /// View: token metadata (NEP-148).
    pub fn ft_metadata(&self) -> &FungibleTokenMetadata {
        &self.metadata
    }
}
```

---

## 4. Internal Transfer Helper

```rust
// NEAR: internal FT transfer with balance checks and event logging
impl FtContract {
    fn internal_transfer(
        &mut self,
        sender_id: &AccountId,
        receiver_id: &AccountId,
        amount: u128,
        memo: Option<String>,
    ) {
        assert_ne!(sender_id, receiver_id, "Cannot transfer to self");
        assert!(amount > 0, "Transfer amount must be positive");

        let sender_balance = self
            .accounts
            .get(sender_id)
            .expect("Sender not registered");
        assert!(sender_balance >= amount, "Insufficient balance");

        let receiver_balance = self
            .accounts
            .get(receiver_id)
            .expect("Receiver not registered — call storage_deposit first");

        self.accounts.insert(sender_id, &(sender_balance - amount));
        self.accounts.insert(receiver_id, &(receiver_balance + amount));

        // NEP-141 event log
        env::log_str(&format!(
            "EVENT_JSON:{{\"standard\":\"nep141\",\"version\":\"1.0.0\",\"event\":\"ft_transfer\",\"data\":[{{\"old_owner_id\":\"{}\",\"new_owner_id\":\"{}\",\"amount\":\"{}\"{}}}]}}",
            sender_id,
            receiver_id,
            amount,
            memo.map(|m| format!(",\"memo\":\"{}\"", m)).unwrap_or_default()
        ));
    }
}
```

---

## 5. Resolve Transfer Callback

```rust
// NEAR: ft_resolve_transfer callback — handle refunds from ft_transfer_call
#[near]
impl FtContract {
    #[private]
    pub fn ft_resolve_transfer(
        &mut self,
        sender_id: AccountId,
        receiver_id: AccountId,
        amount: U128,
    ) -> U128 {
        let amount = amount.0;

        // Check if ft_on_transfer succeeded
        let unused_amount = match env::promise_result(0) {
            near_sdk::PromiseResult::Successful(value) => {
                // Receiver returns how many tokens to refund
                if let Ok(unused) = near_sdk::serde_json::from_slice::<U128>(&value) {
                    std::cmp::min(unused.0, amount)
                } else {
                    amount // If parsing fails, refund everything
                }
            }
            near_sdk::PromiseResult::Failed => amount, // Full refund on failure
        };

        if unused_amount > 0 {
            let receiver_balance = self.accounts.get(&receiver_id).unwrap_or(0);
            let refund = std::cmp::min(unused_amount, receiver_balance);
            if refund > 0 {
                self.accounts.insert(&receiver_id, &(receiver_balance - refund));
                let sender_balance = self.accounts.get(&sender_id).unwrap_or(0);
                self.accounts.insert(&sender_id, &(sender_balance + refund));
            }
        }

        U128(amount - unused_amount) // Return amount actually transferred
    }
}
```

---

## Comment Triggers for FT Development

```rust
// NEAR: fungible token contract with storage registration
// NEAR: ft_transfer with 1 yoctoNEAR security deposit
// NEAR: ft_transfer_call with receiver callback
// NEAR: storage_deposit for FT account registration
// TODO: implement NEP-141 ft_transfer with event logging
// TODO: add ft_resolve_transfer callback for refunds
/// @dev NEP-145 storage management — register before transfer
/// @dev NEP-148 metadata — name, symbol, decimals, icon
```
