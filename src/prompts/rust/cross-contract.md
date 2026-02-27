# Cross-Contract Call Prompts — Rust (`near-sdk` v5.x)

Copilot-optimized prompts for cross-contract calls, the Promise API, and callback patterns.

---

## 1. Basic Cross-Contract Call

```rust
// NEAR: cross-contract call to query another contract's view method
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, Promise, Gas, NearToken, PromiseResult};

const GAS_FOR_CALL: Gas = Gas::from_tgas(10);
const GAS_FOR_CALLBACK: Gas = Gas::from_tgas(10);

#[near(contract_state)]
pub struct Aggregator {
    pub ft_contract: AccountId,
}

#[near]
impl Aggregator {
    /// Query FT balance on another contract, then process in callback.
    pub fn get_ft_balance(&self, account_id: AccountId) -> Promise {
        Promise::new(self.ft_contract.clone())
            .function_call(
                "ft_balance_of".to_string(),
                near_sdk::serde_json::json!({ "account_id": account_id })
                    .to_string()
                    .into_bytes(),
                NearToken::from_yoctonear(0),
                GAS_FOR_CALL,
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_balance_received".to_string(),
                    near_sdk::serde_json::json!({ "account_id": account_id })
                        .to_string()
                        .into_bytes(),
                    NearToken::from_yoctonear(0),
                    GAS_FOR_CALLBACK,
                ),
            )
    }

    /// Callback: process the balance result.
    #[private]
    pub fn on_balance_received(&self, account_id: AccountId) -> U128 {
        match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                let balance: U128 = near_sdk::serde_json::from_slice(&data)
                    .expect("Failed to parse balance");
                env::log_str(&format!("{} has balance: {}", account_id, balance.0));
                balance
            }
            PromiseResult::Failed => {
                env::log_str("Cross-contract call failed");
                U128(0)
            }
        }
    }
}
```

---

## 2. Chained Promises (Sequential Calls)

```rust
// NEAR: chain multiple cross-contract calls sequentially using .then()
#[near]
impl Aggregator {
    /// Step 1: Register storage on FT contract, then transfer tokens.
    #[payable]
    pub fn register_and_transfer(
        &self,
        receiver_id: AccountId,
        amount: U128,
    ) -> Promise {
        // Step 1: storage_deposit on the FT contract
        Promise::new(self.ft_contract.clone())
            .function_call(
                "storage_deposit".to_string(),
                near_sdk::serde_json::json!({ "account_id": receiver_id })
                    .to_string()
                    .into_bytes(),
                NearToken::from_millinear(50), // 0.05 NEAR for storage
                Gas::from_tgas(10),
            )
            // Step 2: ft_transfer after registration completes
            .then(
                Promise::new(self.ft_contract.clone()).function_call(
                    "ft_transfer".to_string(),
                    near_sdk::serde_json::json!({
                        "receiver_id": receiver_id,
                        "amount": amount,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(1),
                    Gas::from_tgas(15),
                ),
            )
            // Step 3: callback to verify result
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_transfer_complete".to_string(),
                    near_sdk::serde_json::json!({
                        "receiver_id": receiver_id,
                        "amount": amount,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    #[private]
    pub fn on_transfer_complete(&self, receiver_id: AccountId, amount: U128) -> bool {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str(&format!(
                    "Transferred {} to {}",
                    amount.0, receiver_id
                ));
                true
            }
            PromiseResult::Failed => {
                env::log_str("Transfer failed");
                false
            }
        }
    }
}
```

---

## 3. Parallel Promises (Promise::and)

```rust
// NEAR: execute multiple cross-contract calls in parallel using Promise::and
#[near]
impl Aggregator {
    /// Query balances from two token contracts simultaneously.
    pub fn get_balances_parallel(
        &self,
        token_a: AccountId,
        token_b: AccountId,
        account_id: AccountId,
    ) -> Promise {
        let call_a = Promise::new(token_a).function_call(
            "ft_balance_of".to_string(),
            near_sdk::serde_json::json!({ "account_id": &account_id })
                .to_string()
                .into_bytes(),
            NearToken::from_yoctonear(0),
            Gas::from_tgas(5),
        );

        let call_b = Promise::new(token_b).function_call(
            "ft_balance_of".to_string(),
            near_sdk::serde_json::json!({ "account_id": &account_id })
                .to_string()
                .into_bytes(),
            NearToken::from_yoctonear(0),
            Gas::from_tgas(5),
        );

        // Execute both in parallel, then callback
        call_a
            .and(call_b)
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_balances_received".to_string(),
                    near_sdk::serde_json::json!({ "account_id": account_id })
                        .to_string()
                        .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    /// Callback for parallel balance queries.
    #[private]
    pub fn on_balances_received(&self, account_id: AccountId) -> (U128, U128) {
        let balance_a = match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                near_sdk::serde_json::from_slice::<U128>(&data).unwrap_or(U128(0))
            }
            PromiseResult::Failed => U128(0),
        };

        let balance_b = match env::promise_result(1) {
            PromiseResult::Successful(data) => {
                near_sdk::serde_json::from_slice::<U128>(&data).unwrap_or(U128(0))
            }
            PromiseResult::Failed => U128(0),
        };

        env::log_str(&format!(
            "{}: token_a={}, token_b={}",
            account_id, balance_a.0, balance_b.0
        ));

        (balance_a, balance_b)
    }
}
```

---

## 4. Promise with Attached NEAR

```rust
// NEAR: cross-contract call with attached NEAR deposit for payable methods
#[near]
impl Aggregator {
    /// Purchase an NFT from a marketplace contract.
    #[payable]
    pub fn buy_nft(&self, marketplace: AccountId, token_id: String) -> Promise {
        let deposit = env::attached_deposit();

        Promise::new(marketplace)
            .function_call(
                "buy".to_string(),
                near_sdk::serde_json::json!({ "token_id": token_id })
                    .to_string()
                    .into_bytes(),
                deposit, // Forward the attached deposit
                Gas::from_tgas(30),
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_nft_purchased".to_string(),
                    near_sdk::serde_json::json!({ "token_id": token_id })
                        .to_string()
                        .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    #[private]
    pub fn on_nft_purchased(&self, token_id: String) -> bool {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str(&format!("NFT {} purchased", token_id));
                true
            }
            PromiseResult::Failed => {
                env::log_str(&format!("NFT {} purchase failed — refunding", token_id));
                // Refund the buyer
                Promise::new(env::predecessor_account_id())
                    .transfer(env::attached_deposit());
                false
            }
        }
    }
}
```

---

## 5. Gas Estimation Guide

```rust
// NEAR: gas allocation strategy for cross-contract calls
//
// Gas budget reference (1 TGas = 10^12 gas units):
//   - Simple view call:           5 TGas
//   - Single state write:        10 TGas
//   - ft_transfer:               15 TGas
//   - ft_transfer_call:          30 TGas  (includes receiver callback)
//   - nft_transfer:              15 TGas
//   - Complex callback chain:    50 TGas
//   - Maximum per transaction:  300 TGas
//
// Rule of thumb: reserve 10 TGas per callback in the chain.
// Always check: total allocated gas across all promises ≤ 300 TGas.

// Example: allocating gas for a 3-step chain
const GAS_STEP_1: Gas = Gas::from_tgas(20);   // storage_deposit
const GAS_STEP_2: Gas = Gas::from_tgas(30);   // ft_transfer_call
const GAS_STEP_3: Gas = Gas::from_tgas(15);   // callback
const GAS_BUFFER: Gas = Gas::from_tgas(5);    // leftover for current contract
// Total: 70 TGas — well within the 300 TGas limit
```

---

## Comment Triggers for Cross-Contract Development

```rust
// NEAR: cross-contract call with callback
// NEAR: chain promises sequentially with .then()
// NEAR: parallel cross-contract calls with Promise::and
// NEAR: forward attached deposit to another contract
// TODO: add callback to handle cross-contract call result
// TODO: implement ft_resolve_transfer callback
/// @dev Promise API — use .then() for sequential, .and() for parallel
/// @dev Gas budget: 10 TGas per callback, 300 TGas max per tx
```
