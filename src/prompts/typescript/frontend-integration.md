# Frontend Integration Prompts — TypeScript

Copilot-optimized prompts for connecting NEAR wallets and calling smart contracts from web frontends.

---

## 1. Wallet Connection with Wallet Selector

```typescript
// NEAR: set up NEAR Wallet Selector with modal UI for React app
import { setupWalletSelector } from "@near-wallet-selector/core";
import { setupModal } from "@near-wallet-selector/modal-ui";
import { setupMyNearWallet } from "@near-wallet-selector/my-near-wallet";
import { setupMeteorWallet } from "@near-wallet-selector/meteor-wallet";
import { setupHereWallet } from "@near-wallet-selector/here-wallet";
import "@near-wallet-selector/modal-ui/styles.css";

const NETWORK_ID = "testnet";
const CONTRACT_ID = "my-contract.testnet";

async function initWallet() {
  const selector = await setupWalletSelector({
    network: NETWORK_ID,
    modules: [
      setupMyNearWallet(),
      setupMeteorWallet(),
      setupHereWallet(),
    ],
  });

  const modal = setupModal(selector, {
    contractId: CONTRACT_ID,
  });

  return { selector, modal };
}

// Show the wallet connection modal
async function connectWallet() {
  const { selector, modal } = await initWallet();
  modal.show();

  // Listen for sign-in
  selector.on("signedIn", () => {
    console.log("Wallet connected");
  });

  return { selector, modal };
}
```

---

## 2. View Method Call (Read-Only, No Wallet)

```typescript
// NEAR: call a view method on a NEAR contract (no wallet needed)
import { providers } from "near-api-js";

const NETWORK_ID = "testnet";
const RPC_URL = NETWORK_ID === "mainnet"
  ? "https://rpc.mainnet.near.org"
  : "https://rpc.testnet.near.org";

async function viewMethod<T>(
  contractId: string,
  methodName: string,
  args: Record<string, unknown> = {}
): Promise<T> {
  const provider = new providers.JsonRpcProvider({ url: RPC_URL });

  const argsBase64 = Buffer.from(JSON.stringify(args)).toString("base64");

  const result = await provider.query({
    request_type: "call_function",
    account_id: contractId,
    method_name: methodName,
    args_base64: argsBase64,
    finality: "final",
  });

  // Decode result bytes to JSON
  const bytes = (result as any).result;
  const text = String.fromCharCode(...bytes);
  return JSON.parse(text) as T;
}

// Usage:
// const balance = await viewMethod<string>("wrap.testnet", "ft_balance_of", {
//   account_id: "alice.testnet",
// });
```

---

## 3. Call Method (State-Changing, Requires Wallet)

```typescript
// NEAR: call a state-changing method via Wallet Selector
import type { WalletSelector } from "@near-wallet-selector/core";
import { utils } from "near-api-js";

async function callMethod(
  selector: WalletSelector,
  contractId: string,
  methodName: string,
  args: Record<string, unknown>,
  deposit: string = "0", // NEAR amount
  gas: string = "30000000000000" // 30 TGas
) {
  const wallet = await selector.wallet();

  const result = await wallet.signAndSendTransaction({
    receiverId: contractId,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName,
          args,
          gas,
          deposit: utils.format.parseNearAmount(deposit) || "0",
        },
      },
    ],
  });

  return result;
}

// Usage:
// await callMethod(selector, "nft.testnet", "nft_mint", {
//   metadata: { title: "My NFT", media: "https://example.com/nft.png" },
//   receiver_id: "alice.testnet",
// }, "0.1"); // 0.1 NEAR deposit for storage
```

---

## 4. React Hook for NEAR Wallet

```typescript
// NEAR: React hook for NEAR wallet state and contract calls
import { useState, useEffect, useCallback } from "react";
import { setupWalletSelector, WalletSelector } from "@near-wallet-selector/core";
import { setupModal, WalletSelectorModal } from "@near-wallet-selector/modal-ui";
import { setupMyNearWallet } from "@near-wallet-selector/my-near-wallet";
import { providers, utils } from "near-api-js";

interface UseNearReturn {
  accountId: string | null;
  selector: WalletSelector | null;
  modal: WalletSelectorModal | null;
  signIn: () => void;
  signOut: () => Promise<void>;
  viewMethod: <T>(contractId: string, method: string, args?: Record<string, unknown>) => Promise<T>;
  callMethod: (
    contractId: string,
    method: string,
    args?: Record<string, unknown>,
    deposit?: string,
    gas?: string
  ) => Promise<any>;
}

export function useNear(contractId: string, networkId: string = "testnet"): UseNearReturn {
  const [selector, setSelector] = useState<WalletSelector | null>(null);
  const [modal, setModal] = useState<WalletSelectorModal | null>(null);
  const [accountId, setAccountId] = useState<string | null>(null);

  useEffect(() => {
    setupWalletSelector({
      network: networkId,
      modules: [setupMyNearWallet()],
    }).then((sel) => {
      setSelector(sel);
      const m = setupModal(sel, { contractId });
      setModal(m);

      // Check existing session
      const state = sel.store.getState();
      const account = state.accounts.find((a) => a.active);
      if (account) setAccountId(account.accountId);

      // Listen for changes
      sel.store.observable.subscribe((state) => {
        const active = state.accounts.find((a) => a.active);
        setAccountId(active?.accountId || null);
      });
    });
  }, [contractId, networkId]);

  const signIn = useCallback(() => modal?.show(), [modal]);

  const signOut = useCallback(async () => {
    if (!selector) return;
    const wallet = await selector.wallet();
    await wallet.signOut();
    setAccountId(null);
  }, [selector]);

  const viewMethod = useCallback(
    async <T,>(cId: string, method: string, args: Record<string, unknown> = {}): Promise<T> => {
      const rpcUrl = networkId === "mainnet"
        ? "https://rpc.mainnet.near.org"
        : "https://rpc.testnet.near.org";
      const provider = new providers.JsonRpcProvider({ url: rpcUrl });
      const result = await provider.query({
        request_type: "call_function",
        account_id: cId,
        method_name: method,
        args_base64: Buffer.from(JSON.stringify(args)).toString("base64"),
        finality: "final",
      });
      const bytes = (result as any).result;
      return JSON.parse(String.fromCharCode(...bytes)) as T;
    },
    [networkId]
  );

  const callMethod = useCallback(
    async (
      cId: string,
      method: string,
      args: Record<string, unknown> = {},
      deposit: string = "0",
      gas: string = "30000000000000"
    ) => {
      if (!selector) throw new Error("Wallet not initialized");
      const wallet = await selector.wallet();
      return wallet.signAndSendTransaction({
        receiverId: cId,
        actions: [
          {
            type: "FunctionCall",
            params: {
              methodName: method,
              args,
              gas,
              deposit: utils.format.parseNearAmount(deposit) || "0",
            },
          },
        ],
      });
    },
    [selector]
  );

  return { accountId, selector, modal, signIn, signOut, viewMethod, callMethod };
}
```

---

## 5. Display Account Balance

```typescript
// NEAR: fetch and display NEAR account balance in a React component
import { providers, utils } from "near-api-js";

async function getAccountBalance(
  accountId: string,
  networkId: string = "testnet"
): Promise<{ available: string; staked: string; total: string }> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const account = await provider.query({
    request_type: "view_account",
    account_id: accountId,
    finality: "final",
  });

  const { amount, locked } = account as any;

  return {
    available: utils.format.formatNearAmount(
      (BigInt(amount) - BigInt(locked)).toString(),
      2
    ),
    staked: utils.format.formatNearAmount(locked, 2),
    total: utils.format.formatNearAmount(amount, 2),
  };
}
```

---

## Comment Triggers

```typescript
// NEAR: set up Wallet Selector with modal UI
// NEAR: call view method on contract (no wallet)
// NEAR: call state-changing method with wallet
// NEAR: React hook for wallet connection and contract calls
// TODO: add wallet connection with Wallet Selector
// TODO: implement view method call via JSON RPC
```
