# Training Examples: Account Creation & Key Management

Complete, working code snippets for NEAR account operations. Open this file alongside your working code to give Copilot better context.

---

## 1. Create a Named Testnet Account

```typescript
// NEAR: create a new named account on testnet
import { connect, keyStores, KeyPair, utils } from "near-api-js";

async function createTestnetAccount(
  creatorAccountId: string,
  newAccountId: string,
  fundingAmountNear: string = "1"
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );

  const near = await connect({
    networkId: "testnet",
    keyStore,
    nodeUrl: "https://rpc.testnet.near.org",
  });

  const creatorAccount = await near.account(creatorAccountId);

  // Generate a new key pair for the account
  const newKeyPair = KeyPair.fromRandom("ed25519");
  await keyStore.setKey("testnet", newAccountId, newKeyPair);

  // Create the account with initial funding
  const result = await creatorAccount.createAccount(
    newAccountId,
    newKeyPair.getPublicKey(),
    BigInt(utils.format.parseNearAmount(fundingAmountNear)!)
  );

  console.log(`Account ${newAccountId} created`);
  console.log(`Public key: ${newKeyPair.getPublicKey().toString()}`);
  console.log(`Tx hash: ${result.transaction.hash}`);

  return { accountId: newAccountId, publicKey: newKeyPair.getPublicKey().toString() };
}

// Usage:
// createTestnetAccount("parent.testnet", "child.parent.testnet", "2");
```

---

## 2. Create an Implicit Account

```typescript
// NEAR: create an implicit account from a key pair (no parent needed)
import { KeyPair } from "near-api-js";
import { writeFileSync, mkdirSync, existsSync } from "fs";
import { join } from "path";

function createImplicitAccount() {
  // Generate a new ED25519 key pair
  const keyPair = KeyPair.fromRandom("ed25519");
  const publicKey = keyPair.getPublicKey().toString();

  // The implicit account ID is the hex-encoded public key (without prefix)
  const implicitAccountId = Buffer.from(
    keyPair.getPublicKey().data
  ).toString("hex");

  // Save credentials
  const credDir = join(process.env.HOME!, ".near-credentials", "testnet");
  if (!existsSync(credDir)) mkdirSync(credDir, { recursive: true });

  writeFileSync(
    join(credDir, `${implicitAccountId}.json`),
    JSON.stringify({
      account_id: implicitAccountId,
      public_key: publicKey,
      private_key: keyPair.toString(),
    })
  );

  console.log(`Implicit account: ${implicitAccountId}`);
  console.log(`Public key: ${publicKey}`);
  console.log(`Send NEAR to this account ID to activate it`);

  return { accountId: implicitAccountId, publicKey, keyPair };
}
```

---

## 3. Add and Delete Access Keys

```typescript
// NEAR: manage access keys — add full-access key, add function-call key, delete key
import { connect, keyStores, KeyPair } from "near-api-js";

async function addFullAccessKey(accountId: string, networkId: string = "testnet") {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({ networkId, keyStore, nodeUrl: "https://rpc.testnet.near.org" });
  const account = await near.account(accountId);

  // Generate new key
  const newKeyPair = KeyPair.fromRandom("ed25519");

  // Add it as a full-access key
  await account.addKey(newKeyPair.getPublicKey());

  // Save to keystore
  await keyStore.setKey(networkId, `${accountId}-backup`, newKeyPair);

  console.log(`Full-access key added: ${newKeyPair.getPublicKey().toString()}`);
  return newKeyPair;
}

async function addFunctionCallKey(
  accountId: string,
  contractId: string,
  methodNames: string[], // Empty array = all methods
  allowance: string = "0.25", // NEAR
  networkId: string = "testnet"
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({ networkId, keyStore, nodeUrl: "https://rpc.testnet.near.org" });
  const account = await near.account(accountId);

  const newKeyPair = KeyPair.fromRandom("ed25519");

  // Add function-call-only key
  await account.addKey(
    newKeyPair.getPublicKey(),
    contractId,
    methodNames,
    BigInt(utils.format.parseNearAmount(allowance)!)
  );

  console.log(`Function-call key for ${contractId}: ${newKeyPair.getPublicKey().toString()}`);
  console.log(`Methods: ${methodNames.length ? methodNames.join(", ") : "all"}`);
  console.log(`Allowance: ${allowance} NEAR`);

  return newKeyPair;
}

async function deleteAccessKey(
  accountId: string,
  publicKeyStr: string,
  networkId: string = "testnet"
) {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({ networkId, keyStore, nodeUrl: "https://rpc.testnet.near.org" });
  const account = await near.account(accountId);

  await account.deleteKey(publicKeyStr);
  console.log(`Key deleted: ${publicKeyStr}`);
}
```

---

## 4. View Account Info and Keys

```typescript
// NEAR: view account state, balance, and access keys
import { connect, keyStores, providers, utils } from "near-api-js";

async function viewAccountInfo(accountId: string, networkId: string = "testnet") {
  const provider = new providers.JsonRpcProvider({
    url: networkId === "mainnet"
      ? "https://rpc.mainnet.near.org"
      : "https://rpc.testnet.near.org",
  });

  // Get account state
  const accountState = await provider.query({
    request_type: "view_account",
    account_id: accountId,
    finality: "final",
  }) as any;

  const info = {
    accountId,
    balance: utils.format.formatNearAmount(accountState.amount, 4),
    locked: utils.format.formatNearAmount(accountState.locked, 4),
    storageUsed: accountState.storage_usage,
    codeHash: accountState.code_hash,
    hasContract: accountState.code_hash !== "11111111111111111111111111111111",
  };

  console.log("Account Info:", info);

  // Get access keys
  const keysResult = await provider.query({
    request_type: "view_access_key_list",
    account_id: accountId,
    finality: "final",
  }) as any;

  const keys = keysResult.keys.map((k: any) => ({
    publicKey: k.public_key,
    accessType: k.access_key.permission === "FullAccess"
      ? "FullAccess"
      : `FunctionCall(${k.access_key.permission.FunctionCall.receiver_id})`,
    nonce: k.access_key.nonce,
  }));

  console.log("Access Keys:", keys);
  return { ...info, keys };
}

// Usage:
// viewAccountInfo("alice.testnet");
```

---

## 5. Rotate Access Keys (Security Best Practice)

```typescript
// NEAR: rotate access keys — add new key, delete old key
async function rotateFullAccessKey(accountId: string, networkId: string = "testnet") {
  const keyStore = new keyStores.UnencryptedFileSystemKeyStore(
    `${process.env.HOME}/.near-credentials`
  );
  const near = await connect({ networkId, keyStore, nodeUrl: "https://rpc.testnet.near.org" });
  const account = await near.account(accountId);

  // Get current key
  const currentKey = await keyStore.getKey(networkId, accountId);
  if (!currentKey) throw new Error("No key found for account");

  const oldPublicKey = currentKey.getPublicKey().toString();

  // Generate new key
  const newKeyPair = KeyPair.fromRandom("ed25519");

  // Add new full-access key
  await account.addKey(newKeyPair.getPublicKey());
  console.log(`New key added: ${newKeyPair.getPublicKey().toString()}`);

  // Save new key to keystore (overwrite old one)
  await keyStore.setKey(networkId, accountId, newKeyPair);

  // Re-connect with new key and delete old key
  const updatedAccount = await near.account(accountId);
  await updatedAccount.deleteKey(oldPublicKey);
  console.log(`Old key deleted: ${oldPublicKey}`);

  return {
    newPublicKey: newKeyPair.getPublicKey().toString(),
    deletedPublicKey: oldPublicKey,
  };
}
```

---

## 6. Account Creation in Rust (Contract-Level)

```rust
// NEAR: create a sub-account from within a smart contract
use near_sdk::{env, near, AccountId, Promise, NearToken, Gas, PublicKey};

#[near(contract_state)]
pub struct AccountFactory {
    pub prefix: String,
}

#[near]
impl AccountFactory {
    #[init]
    pub fn new(prefix: String) -> Self {
        Self { prefix }
    }

    /// Create a new sub-account: {name}.{this_contract}
    #[payable]
    pub fn create_account(&self, name: String, public_key: PublicKey) -> Promise {
        let account_id: AccountId = format!("{}.{}", name, env::current_account_id())
            .parse()
            .expect("Invalid account ID");

        let deposit = env::attached_deposit();
        assert!(
            deposit >= NearToken::from_millinear(100),
            "Minimum 0.1 NEAR required"
        );

        Promise::new(account_id)
            .create_account()
            .add_full_access_key(public_key)
            .transfer(deposit)
    }

    /// Create a sub-account with a contract deployed
    #[payable]
    pub fn create_account_with_contract(
        &self,
        name: String,
        public_key: PublicKey,
        code: Vec<u8>,
    ) -> Promise {
        let account_id: AccountId = format!("{}.{}", name, env::current_account_id())
            .parse()
            .expect("Invalid account ID");

        let deposit = env::attached_deposit();

        Promise::new(account_id)
            .create_account()
            .add_full_access_key(public_key)
            .transfer(deposit)
            .deploy_contract(code)
    }
}
```
