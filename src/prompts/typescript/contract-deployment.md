# Contract Deployment Prompts — TypeScript

Copilot-optimized prompts for deploying, initializing, and upgrading NEAR smart contracts.

---

## 1. Deploy a Contract with near-api-js

```typescript
// NEAR: deploy a compiled WASM contract and call its init method
import { connect, keyStores, utils } from "near-api-js";
import { readFileSync } from "fs";

async function deployContract(
  networkId: string,
  accountId: string,
  wasmPath: string,
  initArgs: Record<string, unknown>
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );

  const near = await connect({
    networkId,
    keyStore,
    nodeUrl:
      networkId === "mainnet"
        ? "https://rpc.mainnet.near.org"
        : "https://rpc.testnet.near.org",
  });

  const account = await near.account(accountId);

  // Read the compiled WASM file
  const wasmBytes = readFileSync(wasmPath);

  // Deploy
  const deployResult = await account.deployContract(wasmBytes);
  console.log("Deploy tx:", deployResult.transaction.hash);

  // Initialize
  const initResult = await account.functionCall({
    contractId: accountId,
    methodName: "new",
    args: initArgs,
    gas: BigInt("100000000000000"), // 100 TGas
  });
  console.log("Init tx:", initResult.transaction.hash);

  return { deployResult, initResult };
}

// Usage:
// deployContract("testnet", "my-contract.testnet", "./res/contract.wasm", {
//   owner_id: "owner.testnet",
// });
```

---

## 2. Deploy with near-cli-rs (Shell Script)

```bash
# NEAR: deploy contract using near-cli-rs
#!/bin/bash
set -euo pipefail

NETWORK="${1:-testnet}"
ACCOUNT_ID="$2"
WASM_PATH="$3"

# Deploy the contract
near contract deploy "$ACCOUNT_ID" \
  use-file "$WASM_PATH" \
  without-init-call \
  network-config "$NETWORK" \
  sign-with-keychain \
  send

echo "Contract deployed to $ACCOUNT_ID on $NETWORK"

# Initialize
near contract call-function as-transaction "$ACCOUNT_ID" \
  new \
  json-args '{"owner_id": "'$ACCOUNT_ID'"}' \
  prepaid-gas '100 Tgas' \
  attached-deposit '0 NEAR' \
  network-config "$NETWORK" \
  sign-with-keychain \
  send

echo "Contract initialized"
```

---

## 3. Create Sub-Account and Deploy

```typescript
// NEAR: create a sub-account, fund it, and deploy a contract to it
import { connect, keyStores, KeyPair, utils } from "near-api-js";
import { readFileSync } from "fs";

async function createAndDeploy(
  parentAccountId: string,
  subAccountName: string,
  wasmPath: string,
  initArgs: Record<string, unknown>,
  fundingAmount: string = "5" // NEAR
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );

  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });

  const parentAccount = await near.account(parentAccountId);
  const subAccountId = `${subAccountName}.${parentAccountId}`;

  // Generate a key pair for the new account
  const keyPair = KeyPair.fromRandom("ed25519");
  await keyStore.setKey("testnet", subAccountId, keyPair);

  // Create the sub-account
  await parentAccount.createAccount(
    subAccountId,
    keyPair.getPublicKey(),
    BigInt(utils.format.parseNearAmount(fundingAmount)!)
  );
  console.log(`Created ${subAccountId} with ${fundingAmount} NEAR`);

  // Deploy contract to the new account
  const newAccount = await near.account(subAccountId);
  const wasmBytes = readFileSync(wasmPath);
  await newAccount.deployContract(wasmBytes);

  // Initialize
  await newAccount.functionCall({
    contractId: subAccountId,
    methodName: "new",
    args: initArgs,
    gas: BigInt("100000000000000"),
  });

  console.log(`Contract deployed and initialized at ${subAccountId}`);
  return subAccountId;
}
```

---

## 4. Upgrade a Contract (Migrate State)

```typescript
// NEAR: upgrade a deployed contract with state migration
import { connect, keyStores } from "near-api-js";
import { readFileSync } from "fs";

async function upgradeContract(
  accountId: string,
  newWasmPath: string,
  migrateArgs?: Record<string, unknown>
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );

  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });

  const account = await near.account(accountId);
  const wasmBytes = readFileSync(newWasmPath);

  // Deploy the new code
  await account.deployContract(wasmBytes);
  console.log("New contract code deployed");

  // If the contract has a migrate method, call it
  if (migrateArgs !== undefined) {
    const migrateResult = await account.functionCall({
      contractId: accountId,
      methodName: "migrate",
      args: migrateArgs,
      gas: BigInt("200000000000000"), // 200 TGas — migrations can be heavy
    });
    console.log("Migration tx:", migrateResult.transaction.hash);
  }

  return true;
}

// Usage:
// upgradeContract("my-contract.testnet", "./res/contract_v2.wasm", {});
```

---

## 5. Batch Deploy Multiple Contracts

```typescript
// NEAR: batch deploy multiple contracts from a config file
interface DeployConfig {
  accountId: string;
  wasmPath: string;
  initMethod: string;
  initArgs: Record<string, unknown>;
}

async function batchDeploy(configs: DeployConfig[]) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );

  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });

  const results: Array<{ accountId: string; success: boolean; error?: string }> = [];

  for (const config of configs) {
    try {
      const account = await near.account(config.accountId);
      const wasmBytes = readFileSync(config.wasmPath);

      await account.deployContract(wasmBytes);
      await account.functionCall({
        contractId: config.accountId,
        methodName: config.initMethod,
        args: config.initArgs,
        gas: BigInt("100000000000000"),
      });

      results.push({ accountId: config.accountId, success: true });
      console.log(`Deployed: ${config.accountId}`);
    } catch (error) {
      results.push({
        accountId: config.accountId,
        success: false,
        error: String(error),
      });
      console.error(`Failed: ${config.accountId} — ${error}`);
    }
  }

  return results;
}
```

---

## Comment Triggers

```typescript
// NEAR: deploy WASM contract to testnet account
// NEAR: create sub-account and deploy contract
// NEAR: upgrade contract with state migration
// TODO: deploy contract and initialize with owner
// TODO: batch deploy contracts from config
```
