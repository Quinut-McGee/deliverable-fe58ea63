# Training Examples: FT Transfer Flows

Complete, working code snippets for fungible token transfer operations. Open this file alongside your working code to improve Copilot's FT-related suggestions.

---

## 1. Complete FT Transfer Flow (TypeScript)

```typescript
// NEAR: full FT transfer flow — check balance, register, transfer, verify
import { connect, keyStores, providers, utils } from "near-api-js";

const RPC_URL = "https://rpc.testnet.near.org";

async function completeFtTransfer(
  senderAccountId: string,
  receiverId: string,
  tokenContract: string,
  amount: string, // Human-readable, e.g. "100.5"
  memo?: string
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: RPC_URL,
  });
  const provider = new providers.JsonRpcProvider({ url: RPC_URL });
  const senderAccount = await near.account(senderAccountId);

  // Step 1: Get token metadata for decimals
  const metadataResult = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "ft_metadata",
    args_base64: Buffer.from("{}").toString("base64"),
    finality: "final",
  });
  const metadata = JSON.parse(
    String.fromCharCode(...(metadataResult as any).result)
  );
  console.log(`Token: ${metadata.name} (${metadata.symbol}), decimals: ${metadata.decimals}`);

  // Step 2: Convert human-readable amount to raw
  const rawAmount = parseTokenAmount(amount, metadata.decimals);
  console.log(`Transferring ${amount} ${metadata.symbol} (raw: ${rawAmount})`);

  // Step 3: Check sender balance
  const senderBalanceResult = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "ft_balance_of",
    args_base64: Buffer.from(JSON.stringify({ account_id: senderAccountId })).toString("base64"),
    finality: "final",
  });
  const senderBalance = JSON.parse(
    String.fromCharCode(...(senderBalanceResult as any).result)
  );
  if (BigInt(senderBalance) < BigInt(rawAmount)) {
    throw new Error(`Insufficient balance: ${senderBalance} < ${rawAmount}`);
  }

  // Step 4: Check if receiver is registered
  const storageResult = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "storage_balance_of",
    args_base64: Buffer.from(JSON.stringify({ account_id: receiverId })).toString("base64"),
    finality: "final",
  });
  const storageBalance = JSON.parse(
    String.fromCharCode(...(storageResult as any).result)
  );

  // Step 5: Register receiver if needed
  if (storageBalance === null) {
    console.log(`Registering ${receiverId} on ${tokenContract}...`);
    await senderAccount.functionCall({
      contractId: tokenContract,
      methodName: "storage_deposit",
      args: { account_id: receiverId },
      gas: BigInt("30000000000000"),
      attachedDeposit: BigInt(utils.format.parseNearAmount("0.00125")!),
    });
    console.log("Registration complete");
  }

  // Step 6: Execute transfer
  const transferResult = await senderAccount.functionCall({
    contractId: tokenContract,
    methodName: "ft_transfer",
    args: {
      receiver_id: receiverId,
      amount: rawAmount,
      memo: memo || null,
    },
    gas: BigInt("30000000000000"),
    attachedDeposit: BigInt("1"), // 1 yoctoNEAR required
  });
  console.log(`Transfer tx: ${transferResult.transaction.hash}`);

  // Step 7: Verify
  const newBalanceResult = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "ft_balance_of",
    args_base64: Buffer.from(JSON.stringify({ account_id: receiverId })).toString("base64"),
    finality: "final",
  });
  const newBalance = JSON.parse(
    String.fromCharCode(...(newBalanceResult as any).result)
  );
  console.log(`Receiver new balance: ${formatTokenAmount(newBalance, metadata.decimals)} ${metadata.symbol}`);

  return transferResult;
}

function parseTokenAmount(amount: string, decimals: number): string {
  const parts = amount.split(".");
  const whole = parts[0];
  const fraction = (parts[1] || "").padEnd(decimals, "0").slice(0, decimals);
  return `${whole}${fraction}`.replace(/^0+/, "") || "0";
}

function formatTokenAmount(rawAmount: string, decimals: number): string {
  const padded = rawAmount.padStart(decimals + 1, "0");
  const whole = padded.slice(0, -decimals) || "0";
  const fraction = padded.slice(-decimals);
  return `${whole}.${fraction}`;
}
```

---

## 2. ft_transfer_call — Deposit Tokens into a Contract

```typescript
// NEAR: ft_transfer_call — deposit tokens into a DeFi pool or vault
async function depositTokensToPool(
  senderAccountId: string,
  tokenContract: string,
  poolContract: string,
  rawAmount: string,
  msg: string = "deposit" // Message interpreted by the pool
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });
  const account = await near.account(senderAccountId);

  // ft_transfer_call: tokens go to poolContract, which gets a callback
  const result = await account.functionCall({
    contractId: tokenContract,
    methodName: "ft_transfer_call",
    args: {
      receiver_id: poolContract,
      amount: rawAmount,
      msg, // The pool contract receives this in ft_on_transfer
    },
    gas: BigInt("50000000000000"), // 50 TGas — includes receiver callback
    attachedDeposit: BigInt("1"), // 1 yoctoNEAR
  });

  console.log(`ft_transfer_call tx: ${result.transaction.hash}`);
  return result;
}
```

---

## 3. Batch FT Transfer to Multiple Recipients

```typescript
// NEAR: batch transfer FT to multiple recipients in one transaction
async function batchFtTransfer(
  senderAccountId: string,
  tokenContract: string,
  recipients: Array<{ accountId: string; amount: string }>,
  networkId: string = "testnet"
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({ networkId, keyStore, nodeUrl: "https://rpc.testnet.near.org" });
  const account = await near.account(senderAccountId);

  const results = [];
  for (const recipient of recipients) {
    try {
      // Ensure registered
      const result = await account.functionCall({
        contractId: tokenContract,
        methodName: "ft_transfer",
        args: {
          receiver_id: recipient.accountId,
          amount: recipient.amount,
        },
        gas: BigInt("30000000000000"),
        attachedDeposit: BigInt("1"),
      });
      results.push({
        accountId: recipient.accountId,
        success: true,
        tx: result.transaction.hash,
      });
      console.log(`Sent ${recipient.amount} to ${recipient.accountId}: ${result.transaction.hash}`);
    } catch (error) {
      results.push({
        accountId: recipient.accountId,
        success: false,
        error: String(error),
      });
      console.error(`Failed to send to ${recipient.accountId}: ${error}`);
    }
  }
  return results;
}
```

---

## 4. Wrapped NEAR (wNEAR) Operations

```typescript
// NEAR: wrap NEAR to wNEAR and unwrap wNEAR to NEAR
const WNEAR_CONTRACT = "wrap.testnet"; // or "wrap.near" on mainnet

async function wrapNear(accountId: string, amountNear: string) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });
  const account = await near.account(accountId);

  // First ensure storage registration
  await account.functionCall({
    contractId: WNEAR_CONTRACT,
    methodName: "storage_deposit",
    args: {},
    gas: BigInt("10000000000000"),
    attachedDeposit: BigInt(utils.format.parseNearAmount("0.00125")!),
  });

  // Wrap: call near_deposit with NEAR attached
  const result = await account.functionCall({
    contractId: WNEAR_CONTRACT,
    methodName: "near_deposit",
    args: {},
    gas: BigInt("10000000000000"),
    attachedDeposit: BigInt(utils.format.parseNearAmount(amountNear)!),
  });

  console.log(`Wrapped ${amountNear} NEAR → wNEAR. Tx: ${result.transaction.hash}`);
  return result;
}

async function unwrapNear(accountId: string, amountNear: string) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });
  const account = await near.account(accountId);

  const rawAmount = utils.format.parseNearAmount(amountNear)!;

  const result = await account.functionCall({
    contractId: WNEAR_CONTRACT,
    methodName: "near_withdraw",
    args: { amount: rawAmount },
    gas: BigInt("10000000000000"),
    attachedDeposit: BigInt("1"), // 1 yoctoNEAR
  });

  console.log(`Unwrapped ${amountNear} wNEAR → NEAR. Tx: ${result.transaction.hash}`);
  return result;
}
```

---

## 5. FT Transfer in Rust (Contract-to-Contract)

```rust
// NEAR: transfer FT from within a contract using cross-contract call
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, Promise, NearToken, Gas};

#[near(contract_state)]
pub struct Treasury {
    pub owner_id: AccountId,
}

#[near]
impl Treasury {
    /// Send FT tokens from this contract's balance to a recipient.
    pub fn send_tokens(
        &self,
        token_contract: AccountId,
        receiver_id: AccountId,
        amount: U128,
        memo: Option<String>,
    ) -> Promise {
        assert_eq!(
            env::predecessor_account_id(),
            self.owner_id,
            "Only owner can send"
        );

        Promise::new(token_contract).function_call(
            "ft_transfer".to_string(),
            near_sdk::serde_json::json!({
                "receiver_id": receiver_id,
                "amount": amount,
                "memo": memo,
            })
            .to_string()
            .into_bytes(),
            NearToken::from_yoctonear(1), // 1 yoctoNEAR required
            Gas::from_tgas(15),
        )
    }

    /// Deposit tokens into a DeFi contract via ft_transfer_call.
    pub fn deposit_to_pool(
        &self,
        token_contract: AccountId,
        pool_contract: AccountId,
        amount: U128,
        msg: String,
    ) -> Promise {
        assert_eq!(
            env::predecessor_account_id(),
            self.owner_id,
            "Only owner"
        );

        Promise::new(token_contract)
            .function_call(
                "ft_transfer_call".to_string(),
                near_sdk::serde_json::json!({
                    "receiver_id": pool_contract,
                    "amount": amount,
                    "msg": msg,
                })
                .to_string()
                .into_bytes(),
                NearToken::from_yoctonear(1),
                Gas::from_tgas(50),
            )
            .then(
                Promise::new(env::current_account_id()).function_call(
                    "on_deposit_complete".to_string(),
                    Vec::new(),
                    NearToken::from_yoctonear(0),
                    Gas::from_tgas(10),
                ),
            )
    }

    #[private]
    pub fn on_deposit_complete(&self) -> bool {
        match env::promise_result(0) {
            near_sdk::PromiseResult::Successful(_) => {
                env::log_str("Deposit successful");
                true
            }
            near_sdk::PromiseResult::Failed => {
                env::log_str("Deposit failed");
                false
            }
        }
    }
}
```
