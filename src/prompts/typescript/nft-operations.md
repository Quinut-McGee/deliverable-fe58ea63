# NFT Operations Prompts — TypeScript

Copilot-optimized prompts for NFT minting, transferring, enumerating, and displaying metadata from a frontend.

---

## 1. Mint an NFT

```typescript
// NEAR: mint an NFT with metadata via wallet transaction
import type { WalletSelector } from "@near-wallet-selector/core";
import { utils } from "near-api-js";

interface NftMetadata {
  title: string;
  description?: string;
  media: string; // URL to the image/media
  media_hash?: string;
  copies?: number;
  extra?: string;
  reference?: string;
  reference_hash?: string;
}

async function mintNft(
  selector: WalletSelector,
  contractId: string,
  metadata: NftMetadata,
  receiverId: string,
  depositNear: string = "0.1" // Storage deposit
) {
  const wallet = await selector.wallet();

  const result = await wallet.signAndSendTransaction({
    receiverId: contractId,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "nft_mint",
          args: {
            metadata,
            receiver_id: receiverId,
          },
          gas: "30000000000000", // 30 TGas
          deposit: utils.format.parseNearAmount(depositNear) || "0",
        },
      },
    ],
  });

  return result;
}
```

---

## 2. Transfer an NFT

```typescript
// NEAR: transfer NFT to another account (requires 1 yoctoNEAR)
async function transferNft(
  selector: WalletSelector,
  contractId: string,
  tokenId: string,
  receiverId: string,
  memo?: string
) {
  const wallet = await selector.wallet();

  const result = await wallet.signAndSendTransaction({
    receiverId: contractId,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "nft_transfer",
          args: {
            receiver_id: receiverId,
            token_id: tokenId,
            memo: memo || null,
          },
          gas: "30000000000000",
          deposit: "1", // 1 yoctoNEAR required for security
        },
      },
    ],
  });

  return result;
}
```

---

## 3. Enumerate NFTs for an Owner

```typescript
// NEAR: get all NFTs owned by an account with pagination
import { providers } from "near-api-js";

interface NftToken {
  token_id: string;
  owner_id: string;
  metadata: {
    title: string | null;
    description: string | null;
    media: string | null;
    media_hash: string | null;
    copies: number | null;
    extra: string | null;
    reference: string | null;
    reference_hash: string | null;
  };
}

async function getNftsForOwner(
  contractId: string,
  ownerId: string,
  fromIndex: number = 0,
  limit: number = 50,
  networkId: string = "testnet"
): Promise<NftToken[]> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.query({
    request_type: "call_function",
    account_id: contractId,
    method_name: "nft_tokens_for_owner",
    args_base64: Buffer.from(
      JSON.stringify({
        account_id: ownerId,
        from_index: fromIndex.toString(),
        limit,
      })
    ).toString("base64"),
    finality: "final",
  });

  const bytes = (result as any).result;
  return JSON.parse(String.fromCharCode(...bytes)) as NftToken[];
}

// Load all NFTs across pages
async function getAllNftsForOwner(
  contractId: string,
  ownerId: string,
  networkId: string = "testnet"
): Promise<NftToken[]> {
  const allTokens: NftToken[] = [];
  let fromIndex = 0;
  const pageSize = 50;

  while (true) {
    const page = await getNftsForOwner(contractId, ownerId, fromIndex, pageSize, networkId);
    allTokens.push(...page);
    if (page.length < pageSize) break;
    fromIndex += pageSize;
  }

  return allTokens;
}
```

---

## 4. Get Single NFT Details

```typescript
// NEAR: fetch a single NFT token by ID with full metadata
async function getNftToken(
  contractId: string,
  tokenId: string,
  networkId: string = "testnet"
): Promise<NftToken | null> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  try {
    const result = await provider.query({
      request_type: "call_function",
      account_id: contractId,
      method_name: "nft_token",
      args_base64: Buffer.from(JSON.stringify({ token_id: tokenId })).toString("base64"),
      finality: "final",
    });

    const bytes = (result as any).result;
    return JSON.parse(String.fromCharCode(...bytes)) as NftToken;
  } catch {
    return null;
  }
}
```

---

## 5. NFT Gallery React Component

```typescript
// NEAR: React component to display NFT gallery for connected wallet
import React, { useEffect, useState } from "react";

interface NftGalleryProps {
  contractId: string;
  ownerId: string;
  networkId?: string;
}

export function NftGallery({ contractId, ownerId, networkId = "testnet" }: NftGalleryProps) {
  const [tokens, setTokens] = useState<NftToken[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    getAllNftsForOwner(contractId, ownerId, networkId)
      .then(setTokens)
      .finally(() => setLoading(false));
  }, [contractId, ownerId, networkId]);

  if (loading) return <div>Loading NFTs...</div>;
  if (tokens.length === 0) return <div>No NFTs found</div>;

  return (
    <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(200px, 1fr))", gap: "16px" }}>
      {tokens.map((token) => (
        <div key={token.token_id} style={{ border: "1px solid #ccc", borderRadius: "8px", padding: "12px" }}>
          {token.metadata.media && (
            <img
              src={token.metadata.media}
              alt={token.metadata.title || "NFT"}
              style={{ width: "100%", borderRadius: "4px" }}
            />
          )}
          <h3 style={{ margin: "8px 0 4px" }}>{token.metadata.title || `#${token.token_id}`}</h3>
          {token.metadata.description && (
            <p style={{ fontSize: "14px", color: "#666" }}>{token.metadata.description}</p>
          )}
          <p style={{ fontSize: "12px", color: "#999" }}>Token ID: {token.token_id}</p>
        </div>
      ))}
    </div>
  );
}
```

---

## 6. Approve NFT for Marketplace

```typescript
// NEAR: approve a marketplace contract to transfer an NFT
async function approveNftForMarketplace(
  selector: WalletSelector,
  nftContractId: string,
  tokenId: string,
  marketplaceId: string,
  price?: string, // Sale price in NEAR
  depositNear: string = "0.01"
) {
  const wallet = await selector.wallet();

  const msg = price
    ? JSON.stringify({ sale_conditions: { near: utils.format.parseNearAmount(price) } })
    : undefined;

  const result = await wallet.signAndSendTransaction({
    receiverId: nftContractId,
    actions: [
      {
        type: "FunctionCall",
        params: {
          methodName: "nft_approve",
          args: {
            token_id: tokenId,
            account_id: marketplaceId,
            msg,
          },
          gas: "30000000000000",
          deposit: utils.format.parseNearAmount(depositNear) || "0",
        },
      },
    ],
  });

  return result;
}
```

---

## Comment Triggers

```typescript
// NEAR: mint NFT with metadata and media URL
// NEAR: transfer NFT to another account
// NEAR: enumerate all NFTs for owner with pagination
// NEAR: React NFT gallery component
// TODO: approve marketplace to transfer NFT
// TODO: display NFT metadata with image preview
```
