# FT Operations Prompts — TypeScript

Copilot-optimized prompts for fungible token operations: transfers, balances, and storage management.

---

## 1. Check FT Balance

```typescript
// NEAR: check fungible token balance for an account
import { providers } from "near-api-js";

async function getFtBalance(
  tokenContract: string,
  accountId: string,
  networkId: string = "testnet"
): Promise<string> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "ft_balance_of",
    args_base64: Buffer.from(JSON.stringify({ account_id: accountId })).toString("base64"),
    finality: "final",
  });

  const bytes = (result as any).result;
  const balanceStr = JSON.parse(String.fromCharCode(...bytes));
  return balanceStr; // Raw balance string (in smallest unit)
}

// Format with decimals
async function getFormattedFtBalance(
  tokenContract: string,
  accountId: string,
  networkId: string = "testnet"
): Promise<string> {
  const rawBalance = await getFtBalance(tokenContract, accountId, networkId);
  const metadata = await getFtMetadata(tokenContract, networkId);
  const decimals = metadata.decimals;

  const balance = BigInt(rawBalance);
  const divisor = BigInt(10) ** BigInt(decimals);
  const whole = balance / divisor;
  const fraction = (balance % divisor).toString().padStart(decimals, "0");

  return `${whole}.${fraction}`;
}
```

---

## 2. Get FT Metadata

```typescript
// NEAR: fetch fungible token metadata (name, symbol, decimals, icon)
interface FtMetadata {
  spec: string;
  name: string;
  symbol: string;
  icon: string | null;
  reference: string | null;
  reference_hash: string | null;
  decimals: number;
}

async function getFtMetadata(
  tokenContract: string,
  networkId: string = "testnet"
): Promise<FtMetadata> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "ft_metadata",
    args_base64: Buffer.from("{}").toString("base64"),
    finality: "final",
  });

  const bytes = (result as any).result;
  return JSON.parse(String.fromCharCode(...bytes)) as FtMetadata;
}
```

---

## 3. Storage Deposit Before Transfer

```typescript
// NEAR: register receiver account for FT storage before sending tokens
import type { WalletSelector } from "@near-wallet-selector/core";
import { utils } from "near-api-js";

async function ensureStorageDeposit(
  selector: WalletSelector,
  tokenContract: string,
  receiverId: string
): Promise<boolean> {
  // Check if already registered
  const rpcUrl = "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.query({
    request_type: "call_function",
    account_id: tokenContract,
    method_name: "storage_balance_of",
    args_base64: Buffer.from(JSON.stringify({ account_id: receiverId })).toString("base64"),
    finality: "final",
  });

  const bytes = (result as any).result;
  const storageBalance = JSON.parse(String.fromCharCode(...bytes));

  if (storageBalance !== null) {
    return true; // Already registered
  }

  // Register by calling storage_deposit
  const wallet = await selector.wallet();
  await wallet.signAndSendTransaction({
    receiverId: tokenContract,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "storage_deposit",
          args: { account_id: receiverId },
          gas: "30000000000000",
          deposit: utils.format.parseNearAmount("0.00125") || "0", // Standard FT storage cost
        },
      },
    ],
  });

  return true;
}
```

---

## 4. FT Transfer

```typescript
// NEAR: transfer fungible tokens to another account with storage check
async function transferFt(
  selector: WalletSelector,
  tokenContract: string,
  receiverId: string,
  amount: string, // Human-readable amount (e.g., "10.5")
  decimals: number,
  memo?: string
) {
  // Convert to raw amount
  const parts = amount.split(".");
  const whole = parts[0];
  const fraction = (parts[1] || "").padEnd(decimals, "0").slice(0, decimals);
  const rawAmount = `${whole}${fraction}`.replace(/^0+/, "") || "0";

  // Ensure receiver is registered
  await ensureStorageDeposit(selector, tokenContract, receiverId);

  // Execute transfer
  const wallet = await selector.wallet();
  const result = await wallet.signAndSendTransaction({
    receiverId: tokenContract,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "ft_transfer",
          args: {
            receiver_id: receiverId,
            amount: rawAmount,
            memo: memo || null,
          },
          gas: "30000000000000", // 30 TGas
          deposit: "1", // 1 yoctoNEAR for security
        },
      },
    ],
  });

  return result;
}
```

---

## 5. FT Transfer Call (Send to Contract)

```typescript
// NEAR: ft_transfer_call — send tokens to a contract with a message
async function ftTransferCall(
  selector: WalletSelector,
  tokenContract: string,
  receiverContract: string,
  amount: string, // Raw amount in smallest unit
  msg: string // Message interpreted by the receiver contract
) {
  const wallet = await selector.wallet();

  const result = await wallet.signAndSendTransaction({
    receiverId: tokenContract,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "ft_transfer_call",
          args: {
            receiver_id: receiverContract,
            amount,
            msg,
          },
          gas: "50000000000000", // 50 TGas — includes receiver callback
          deposit: "1", // 1 yoctoNEAR
        },
      },
    ],
  });

  return result;
}

// Usage: deposit tokens into a DeFi pool
// await ftTransferCall(selector, "usdc.testnet", "pool.testnet", "1000000", "swap");
```

---

## 6. List FT Holdings for an Account

```typescript
// NEAR: list all fungible token holdings for an account using Indexer API
interface FtHolding {
  contract: string;
  symbol: string;
  balance: string;
  formattedBalance: string;
  decimals: number;
  icon: string | null;
}

async function listFtHoldings(
  accountId: string,
  networkId: string = "testnet"
): Promise<FtHolding[]> {
  // Use NEAR Enhanced API / Indexer
  const baseUrl = networkId === "mainnet"
    ? "https://api.nearblocks.io/v1"
    : "https://api-testnet.nearblocks.io/v1";

  const response = await fetch(
    `${baseUrl}/account/${accountId}/tokens`
  );
  const data = await response.json();

  // Fallback: manually query known token contracts
  const knownTokens = networkId === "mainnet"
    ? ["wrap.near", "usdt.tether-token.near", "token.sweat"]
    : ["wrap.testnet"];

  const holdings: FtHolding[] = [];

  for (const tokenContract of knownTokens) {
    try {
      const balance = await getFtBalance(tokenContract, accountId, networkId);
      if (BigInt(balance) > 0n) {
        const metadata = await getFtMetadata(tokenContract, networkId);
        const divisor = BigInt(10) ** BigInt(metadata.decimals);
        const formatted = `${BigInt(balance) / divisor}.${(BigInt(balance) % divisor).toString().padStart(metadata.decimals, "0")}`;

        holdings.push({
          contract: tokenContract,
          symbol: metadata.symbol,
          balance,
          formattedBalance: formatted,
          decimals: metadata.decimals,
          icon: metadata.icon,
        });
      }
    } catch {
      // Token contract may not exist or account not registered
    }
  }

  return holdings;
}
```

---

## Comment Triggers

```typescript
// NEAR: check FT balance for account
// NEAR: transfer fungible tokens with storage deposit
// NEAR: ft_transfer_call to send tokens to a contract
// NEAR: get FT metadata (name, symbol, decimals)
// TODO: add storage_deposit before FT transfer
// TODO: list all FT holdings for account
```
