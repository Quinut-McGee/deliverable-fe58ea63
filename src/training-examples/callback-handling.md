# Training Examples: Promise Callbacks & Error Handling

Complete, working code snippets for NEAR cross-contract callbacks and error handling patterns.

---

## 1. Basic Callback Pattern

```rust
// NEAR: basic cross-contract call with callback and error handling
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, Promise, Gas, NearToken, PromiseResult};

const CALL_GAS: Gas = Gas::from_tgas(10);
const CALLBACK_GAS: Gas = Gas::from_tgas(10);

#[near(contract_state)]
pub struct MyContract {
    pub ft_contract: AccountId,
    pub last_balance: u128,
}

#[near]
impl MyContract {
    /// Initiate: query balance from external contract.
    pub fn check_balance(&self, account_id: AccountId) -> Promise {
        Promise::new(self.ft_contract.clone())
            .function_call(
                "ft_balance_of".to_string(),
                near_sdk::serde_json::json!({ "account_id": account_id })
                    .to_string()
                    .into_bytes(),
                NearToken::from_yoctonear(0),
                CALL_GAS,
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_balance_checked".to_string(),
                    near_sdk::serde_json::json!({ "account_id": account_id })
                        .to_string()
                        .into_bytes(),
                    NearToken::from_yoctonear(0),
                    CALLBACK_GAS,
                ),
            )
    }

    /// Callback: process the result of the cross-contract call.
    #[private] // Only this contract can call this method
    pub fn on_balance_checked(&mut self, account_id: AccountId) -> U128 {
        // promise_result(0) gets the result of the first promise in the chain
        match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                // Parse the returned data
                let balance: U128 = near_sdk::serde_json::from_slice(&data)
                    .expect("Failed to parse balance response");
                self.last_balance = balance.0;
                env::log_str(&format!("Balance for {}: {}", account_id, balance.0));
                balance
            }
            PromiseResult::Failed => {
                // The cross-contract call failed
                env::log_str(&format!("Failed to get balance for {}", account_id));
                U128(0)
            }
        }
    }
}
```

---

## 2. Callback with Rollback on Failure

```rust
// NEAR: cross-contract call with state rollback on failure
#[near(contract_state)]
pub struct Escrow {
    pub owner_id: AccountId,
    pub balances: near_sdk::collections::LookupMap<AccountId, u128>,
}

#[near]
impl Escrow {
    /// Transfer tokens: debit locally, then cross-contract transfer.
    /// If cross-contract fails, callback rolls back the debit.
    #[payable]
    pub fn transfer_tokens(
        &mut self,
        ft_contract: AccountId,
        receiver_id: AccountId,
        amount: U128,
    ) -> Promise {
        let sender_id = env::predecessor_account_id();

        // Step 1: Debit sender's balance optimistically
        let sender_balance = self.balances.get(&sender_id).unwrap_or(0);
        assert!(sender_balance >= amount.0, "Insufficient balance");
        self.balances.insert(&sender_id, &(sender_balance - amount.0));

        // Step 2: Execute cross-contract transfer
        Promise::new(ft_contract)
            .function_call(
                "ft_transfer".to_string(),
                near_sdk::serde_json::json!({
                    "receiver_id": receiver_id,
                    "amount": amount,
                })
                .to_string()
                .into_bytes(),
                NearToken::from_yoctonear(1),
                Gas::from_tgas(15),
            )
            // Step 3: Callback to verify or rollback
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_transfer_result".to_string(),
                    near_sdk::serde_json::json!({
                        "sender_id": sender_id,
                        "amount": amount,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    /// Callback: if transfer failed, refund the sender.
    #[private]
    pub fn on_transfer_result(&mut self, sender_id: AccountId, amount: U128) -> bool {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str(&format!("Transfer of {} succeeded", amount.0));
                true
            }
            PromiseResult::Failed => {
                // ROLLBACK: re-credit sender's balance
                env::log_str(&format!(
                    "Transfer failed — rolling back {} to {}",
                    amount.0, sender_id
                ));
                let current = self.balances.get(&sender_id).unwrap_or(0);
                self.balances.insert(&sender_id, &(current + amount.0));
                false
            }
        }
    }
}
```

---

## 3. Multiple Promise Results (Parallel Calls)

```rust
// NEAR: handle results from parallel cross-contract calls
#[near]
impl MyContract {
    /// Query two token contracts in parallel.
    pub fn get_two_balances(
        &self,
        token_a: AccountId,
        token_b: AccountId,
        account_id: AccountId,
    ) -> Promise {
        let args = near_sdk::serde_json::json!({ "account_id": &account_id })
            .to_string()
            .into_bytes();

        let call_a = Promise::new(token_a).function_call(
            "ft_balance_of".to_string(),
            args.clone(),
            NearToken::from_yoctonear(0),
            Gas::from_tgas(5),
        );

        let call_b = Promise::new(token_b).function_call(
            "ft_balance_of".to_string(),
            args,
            NearToken::from_yoctonear(0),
            Gas::from_tgas(5),
        );

        call_a
            .and(call_b) // Execute in parallel
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_two_balances".to_string(),
                    Vec::new(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    /// Callback: access each parallel result by index.
    #[private]
    pub fn on_two_balances(&self) -> (U128, U128) {
        // promise_result(0) = first call (token_a)
        let balance_a = match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                near_sdk::serde_json::from_slice::<U128>(&data).unwrap_or(U128(0))
            }
            PromiseResult::Failed => {
                env::log_str("Token A query failed");
                U128(0)
            }
        };

        // promise_result(1) = second call (token_b)
        let balance_b = match env::promise_result(1) {
            PromiseResult::Successful(data) => {
                near_sdk::serde_json::from_slice::<U128>(&data).unwrap_or(U128(0))
            }
            PromiseResult::Failed => {
                env::log_str("Token B query failed");
                U128(0)
            }
        };

        env::log_str(&format!("Balances: A={}, B={}", balance_a.0, balance_b.0));
        (balance_a, balance_b)
    }
}
```

---

## 4. ft_resolve_transfer — Standard Callback Pattern

```rust
// NEAR: ft_resolve_transfer — the standard NEP-141 callback for ft_transfer_call
#[near]
impl FtContract {
    /// Called after ft_on_transfer completes on the receiver.
    /// Handles refunding unused tokens back to the sender.
    #[private]
    pub fn ft_resolve_transfer(
        &mut self,
        sender_id: AccountId,
        receiver_id: AccountId,
        amount: U128,
    ) -> U128 {
        let total = amount.0;

        // Get the result from ft_on_transfer
        let unused_tokens = match env::promise_result(0) {
            PromiseResult::Successful(value) => {
                // ft_on_transfer returns how many tokens to refund
                match near_sdk::serde_json::from_slice::<U128>(&value) {
                    Ok(unused) => {
                        // Can't refund more than was sent
                        std::cmp::min(unused.0, total)
                    }
                    Err(_) => {
                        // If we can't parse, assume all tokens used
                        env::log_str("Warning: could not parse ft_on_transfer result");
                        0
                    }
                }
            }
            PromiseResult::Failed => {
                // ft_on_transfer panicked — refund everything
                env::log_str("ft_on_transfer failed — full refund");
                total
            }
        };

        // Process refund
        if unused_tokens > 0 {
            // Get receiver's current balance
            let receiver_balance = self.internal_get_balance(&receiver_id);
            // Only refund what the receiver actually has
            let actual_refund = std::cmp::min(unused_tokens, receiver_balance);

            if actual_refund > 0 {
                // Debit receiver, credit sender
                self.internal_set_balance(&receiver_id, receiver_balance - actual_refund);
                let sender_balance = self.internal_get_balance(&sender_id);
                self.internal_set_balance(&sender_id, sender_balance + actual_refund);

                env::log_str(&format!(
                    "Refunded {} tokens from {} to {}",
                    actual_refund, receiver_id, sender_id
                ));

                // Return how many tokens were actually used
                return U128(total - actual_refund);
            }
        }

        // All tokens were used
        U128(total)
    }
}
```

---

## 5. Error Handling Patterns

```rust
// NEAR: common error handling patterns in callbacks

#[near]
impl MyContract {
    /// Pattern 1: Log and return default on failure
    #[private]
    pub fn on_query_result(&self) -> String {
        match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                String::from_utf8(data).unwrap_or_else(|_| "invalid utf8".to_string())
            }
            PromiseResult::Failed => {
                env::log_str("Query failed — returning default");
                "default_value".to_string()
            }
        }
    }

    /// Pattern 2: Panic to revert all state changes in this receipt
    #[private]
    pub fn on_critical_result(&mut self) {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str("Critical operation succeeded");
            }
            PromiseResult::Failed => {
                // Panicking reverts all state changes in this callback
                panic!("Critical operation failed — reverting state");
            }
        }
    }

    /// Pattern 3: Refund attached deposit on failure
    #[private]
    pub fn on_purchase_result(&self, buyer_id: AccountId, deposit: NearToken) -> bool {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str("Purchase succeeded");
                true
            }
            PromiseResult::Failed => {
                env::log_str("Purchase failed — refunding buyer");
                Promise::new(buyer_id).transfer(deposit);
                false
            }
        }
    }

    /// Pattern 4: Graceful degradation — try alternative on failure
    #[private]
    pub fn on_primary_result(&self, fallback_contract: AccountId) -> Promise {
        match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                // Use primary result
                Promise::new(env::current_account_id()).function_call(
                    "process_data".to_string(),
                    data,
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(5),
                )
            }
            PromiseResult::Failed => {
                // Fall back to alternative contract
                env::log_str("Primary failed — trying fallback");
                Promise::new(fallback_contract).function_call(
                    "get_data".to_string(),
                    Vec::new(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                )
            }
        }
    }
}
```

---

## 6. TypeScript: Handling Transaction Results

```typescript
// NEAR: handle transaction results and parse logs/errors in TypeScript
import { providers } from "near-api-js";

interface TransactionOutcome {
  success: boolean;
  txHash: string;
  logs: string[];
  error?: string;
  gasUsed: string;
}

async function parseTransactionResult(
  txHash: string,
  senderAccountId: string,
  networkId: string = "testnet"
): Promise<TransactionOutcome> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.txStatus(txHash, senderAccountId);

  // Collect logs from all receipts
  const logs: string[] = [];
  let totalGasBurnt = BigInt(0);
  let hasFailure = false;
  let errorMessage: string | undefined;

  for (const outcome of result.receipts_outcome) {
    const receiptLogs = outcome.outcome.logs;
    logs.push(...receiptLogs);
    totalGasBurnt += BigInt(outcome.outcome.gas_burnt);

    if (
      typeof outcome.outcome.status === "object" &&
      "Failure" in outcome.outcome.status
    ) {
      hasFailure = true;
      errorMessage = JSON.stringify(outcome.outcome.status.Failure);
    }
  }

  return {
    success: !hasFailure,
    txHash,
    logs,
    error: errorMessage,
    gasUsed: `${Number(totalGasBurnt) / 1e12} TGas`,
  };
}
```
