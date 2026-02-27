# Training Examples: Cross-Contract Call Patterns

Complete, working code snippets for cross-contract interactions on NEAR.

---

## 1. Simple View Call from Contract

```rust
// NEAR: query another contract's view method and process in callback
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, Promise, Gas, NearToken, PromiseResult};

#[near(contract_state)]
pub struct PriceOracle {
    pub price_feed: AccountId,
    pub cached_price: u128,
}

#[near]
impl PriceOracle {
    /// Fetch the latest price from the price feed contract.
    pub fn refresh_price(&self, token_id: String) -> Promise {
        Promise::new(self.price_feed.clone())
            .function_call(
                "get_price".to_string(),
                near_sdk::serde_json::json!({ "token_id": token_id })
                    .to_string()
                    .into_bytes(),
                NearToken::from_yoctonear(0),
                Gas::from_tgas(5),
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_price_received".to_string(),
                    Vec::new(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(5),
                ),
            )
    }

    #[private]
    pub fn on_price_received(&mut self) -> U128 {
        match env::promise_result(0) {
            PromiseResult::Successful(data) => {
                let price: U128 = near_sdk::serde_json::from_slice(&data)
                    .expect("Invalid price data");
                self.cached_price = price.0;
                env::log_str(&format!("Price updated: {}", price.0));
                price
            }
            PromiseResult::Failed => {
                env::log_str("Price fetch failed — using cached");
                U128(self.cached_price)
            }
        }
    }
}
```

---

## 2. Multi-Step Transaction Chain

```rust
// NEAR: three-step cross-contract chain: register → transfer → verify
#[near(contract_state)]
pub struct TokenBridge {
    pub source_token: AccountId,
    pub dest_token: AccountId,
}

#[near]
impl TokenBridge {
    /// Bridge tokens: register on dest, transfer source, mint dest.
    #[payable]
    pub fn bridge_tokens(
        &mut self,
        receiver_id: AccountId,
        amount: U128,
    ) -> Promise {
        let sender_id = env::predecessor_account_id();

        // Step 1: Ensure receiver is registered on destination token
        Promise::new(self.dest_token.clone())
            .function_call(
                "storage_deposit".to_string(),
                near_sdk::serde_json::json!({ "account_id": &receiver_id })
                    .to_string()
                    .into_bytes(),
                NearToken::from_millinear(50),
                Gas::from_tgas(10),
            )
            // Step 2: Burn source tokens (via ft_transfer_call to this contract)
            .then(
                Promise::new(self.source_token.clone()).function_call(
                    "ft_transfer".to_string(),
                    near_sdk::serde_json::json!({
                        "receiver_id": env::current_account_id(),
                        "amount": amount,
                        "memo": "bridge_burn",
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(1),
                    Gas::from_tgas(15),
                ),
            )
            // Step 3: Mint destination tokens
            .then(
                Promise::new(self.dest_token.clone()).function_call(
                    "ft_mint".to_string(),
                    near_sdk::serde_json::json!({
                        "receiver_id": receiver_id,
                        "amount": amount,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(15),
                ),
            )
            // Step 4: Verify the entire chain
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_bridge_complete".to_string(),
                    near_sdk::serde_json::json!({
                        "sender_id": sender_id,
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
    pub fn on_bridge_complete(
        &self,
        sender_id: AccountId,
        receiver_id: AccountId,
        amount: U128,
    ) -> bool {
        // In a chained .then(), promise_result(0) is the result of the
        // immediately preceding promise (Step 3: ft_mint)
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str(&format!(
                    "Bridge complete: {} sent {} tokens to {}",
                    sender_id, amount.0, receiver_id
                ));
                true
            }
            PromiseResult::Failed => {
                env::log_str("Bridge failed at mint step");
                false
            }
        }
    }
}
```

---

## 3. Cross-Contract Call from TypeScript

```typescript
// NEAR: execute a cross-contract call from TypeScript (frontend or script)
import { connect, keyStores, utils } from "near-api-js";

async function crossContractCall(
  callerAccountId: string,
  contractA: string,
  methodA: string,
  argsA: Record<string, unknown>,
  depositNear: string = "0",
  gasString: string = "100000000000000" // 100 TGas
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });

  const account = await near.account(callerAccountId);

  const result = await account.functionCall({
    contractId: contractA,
    methodName: methodA,
    args: argsA,
    gas: BigInt(gasString),
    attachedDeposit: BigInt(utils.format.parseNearAmount(depositNear) || "0"),
  });

  // Parse transaction outcome
  const successValue = result.status?.SuccessValue;
  if (successValue) {
    const decoded = Buffer.from(successValue, "base64").toString();
    try {
      return JSON.parse(decoded);
    } catch {
      return decoded;
    }
  }

  return result;
}

// Example: Call a contract that internally makes cross-contract calls
// The gas budget covers all chained calls inside the contract
// crossContractCall("alice.testnet", "bridge.testnet", "bridge_tokens", {
//   receiver_id: "bob.testnet",
//   amount: "1000000000000000000",
// }, "0.1", "200000000000000"); // 200 TGas for multi-step
```

---

## 4. Batch Actions in a Single Transaction

```typescript
// NEAR: send multiple actions to multiple contracts in one transaction
import type { WalletSelector } from "@near-wallet-selector/core";
import { utils } from "near-api-js";

async function batchTransaction(
  selector: WalletSelector,
  transactions: Array<{
    receiverId: string;
    actions: Array<{
      methodName: string;
      args: Record<string, unknown>;
      gas?: string;
      deposit?: string;
    }>;
  }>
) {
  const wallet = await selector.wallet();

  const formattedTxs = transactions.map((tx) => ({
    receiverId: tx.receiverId,
    actions: tx.actions.map((action) => ({
      type: "FunctionCall" as const,
      params: {
        methodName: action.methodName,
        args: action.args,
        gas: action.gas || "30000000000000",
        deposit: action.deposit || "0",
      },
    })),
  }));

  const results = await wallet.signAndSendTransactions({
    transactions: formattedTxs,
  });

  return results;
}

// Example: Register + Transfer in one user interaction
// await batchTransaction(selector, [
//   {
//     receiverId: "usdc.testnet",
//     actions: [
//       {
//         methodName: "storage_deposit",
//         args: { account_id: "bob.testnet" },
//         deposit: utils.format.parseNearAmount("0.00125")!,
//       },
//       {
//         methodName: "ft_transfer",
//         args: { receiver_id: "bob.testnet", amount: "1000000" },
//         deposit: "1",
//       },
//     ],
//   },
// ]);
```

---

## 5. Factory Pattern — Deploy & Initialize via Cross-Contract

```rust
// NEAR: factory contract that deploys child contracts
use near_sdk::{env, near, AccountId, Promise, NearToken, Gas, PublicKey};

const CHILD_CONTRACT_CODE: &[u8] = include_bytes!("../../res/child_contract.wasm");

#[near(contract_state)]
pub struct Factory {
    pub owner_id: AccountId,
    pub child_count: u64,
}

#[near]
impl Factory {
    #[init]
    pub fn new(owner_id: AccountId) -> Self {
        Self { owner_id, child_count: 0 }
    }

    /// Deploy a new child contract as a sub-account.
    #[payable]
    pub fn create_child(
        &mut self,
        name: String,
        init_args: near_sdk::serde_json::Value,
    ) -> Promise {
        let child_account: AccountId = format!("{}.{}", name, env::current_account_id())
            .parse()
            .expect("Invalid child account name");

        let deposit = env::attached_deposit();
        assert!(deposit >= NearToken::from_near(3), "Min 3 NEAR for deployment");

        self.child_count += 1;

        Promise::new(child_account.clone())
            .create_account()
            .transfer(deposit)
            .deploy_contract(CHILD_CONTRACT_CODE.to_vec())
            .function_call(
                "new".to_string(),
                init_args.to_string().into_bytes(),
                NearToken::from_yoctonear(0),
                Gas::from_tgas(20),
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_child_created".to_string(),
                    near_sdk::serde_json::json!({ "child_account": child_account })
                        .to_string()
                        .into_bytes(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(5),
                ),
            )
    }

    #[private]
    pub fn on_child_created(&mut self, child_account: AccountId) -> bool {
        match env::promise_result(0) {
            PromiseResult::Successful(_) => {
                env::log_str(&format!("Child contract created: {}", child_account));
                true
            }
            PromiseResult::Failed => {
                self.child_count -= 1;
                env::log_str(&format!("Failed to create child: {}", child_account));
                false
            }
        }
    }
}
```
