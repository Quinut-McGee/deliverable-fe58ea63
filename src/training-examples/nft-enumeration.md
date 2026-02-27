# Training Examples: NFT Enumeration & Metadata

Complete, working code snippets for NFT enumeration and metadata operations.

---

## 1. Enumerate All NFTs from a Contract

```typescript
// NEAR: paginate through all NFTs on a contract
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

async function enumerateAllNfts(
  contractId: string,
  networkId: string = "testnet"
): Promise<NftToken[]> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  // First get total supply
  const supplyResult = await provider.query({
    request_type: "call_function",
    account_id: contractId,
    method_name: "nft_total_supply",
    args_base64: Buffer.from("{}").toString("base64"),
    finality: "final",
  });
  const totalSupply = parseInt(
    JSON.parse(String.fromCharCode(...(supplyResult as any).result))
  );
  console.log(`Total NFTs: ${totalSupply}`);

  // Paginate through all tokens
  const allTokens: NftToken[] = [];
  const pageSize = 50;

  for (let offset = 0; offset < totalSupply; offset += pageSize) {
    const result = await provider.query({
      request_type: "call_function",
      account_id: contractId,
      method_name: "nft_tokens",
      args_base64: Buffer.from(
        JSON.stringify({ from_index: offset.toString(), limit: pageSize })
      ).toString("base64"),
      finality: "final",
    });

    const tokens: NftToken[] = JSON.parse(
      String.fromCharCode(...(result as any).result)
    );
    allTokens.push(...tokens);
    console.log(`Fetched ${allTokens.length}/${totalSupply}`);
  }

  return allTokens;
}
```

---

## 2. Get NFTs for a Specific Owner

```typescript
// NEAR: get all NFTs owned by a specific account
async function getNftsForOwner(
  contractId: string,
  ownerId: string,
  networkId: string = "testnet"
): Promise<NftToken[]> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  // Get owner's token count
  const countResult = await provider.query({
    request_type: "call_function",
    account_id: contractId,
    method_name: "nft_supply_for_owner",
    args_base64: Buffer.from(JSON.stringify({ account_id: ownerId })).toString("base64"),
    finality: "final",
  });
  const count = parseInt(
    JSON.parse(String.fromCharCode(...(countResult as any).result))
  );
  console.log(`${ownerId} owns ${count} NFTs on ${contractId}`);

  // Fetch all with pagination
  const tokens: NftToken[] = [];
  const pageSize = 50;

  for (let offset = 0; offset < count; offset += pageSize) {
    const result = await provider.query({
      request_type: "call_function",
      account_id: contractId,
      method_name: "nft_tokens_for_owner",
      args_base64: Buffer.from(
        JSON.stringify({
          account_id: ownerId,
          from_index: offset.toString(),
          limit: pageSize,
        })
      ).toString("base64"),
      finality: "final",
    });

    const page: NftToken[] = JSON.parse(
      String.fromCharCode(...(result as any).result)
    );
    tokens.push(...page);
  }

  return tokens;
}
```

---

## 3. Fetch and Display NFT Metadata

```typescript
// NEAR: fetch NFT metadata and resolve media URLs
interface NftContractMetadata {
  spec: string;
  name: string;
  symbol: string;
  icon: string | null;
  base_uri: string | null;
  reference: string | null;
  reference_hash: string | null;
}

async function getContractMetadata(
  contractId: string,
  networkId: string = "testnet"
): Promise<NftContractMetadata> {
  const rpcUrl = networkId === "mainnet"
    ? "https://rpc.mainnet.near.org"
    : "https://rpc.testnet.near.org";
  const provider = new providers.JsonRpcProvider({ url: rpcUrl });

  const result = await provider.query({
    request_type: "call_function",
    account_id: contractId,
    method_name: "nft_metadata",
    args_base64: Buffer.from("{}").toString("base64"),
    finality: "final",
  });

  return JSON.parse(String.fromCharCode(...(result as any).result));
}

// Resolve media URL — handle IPFS and base_uri
function resolveMediaUrl(
  token: NftToken,
  contractMeta: NftContractMetadata
): string | null {
  const media = token.metadata.media;
  if (!media) return null;

  // Already a full URL
  if (media.startsWith("http://") || media.startsWith("https://")) {
    return media;
  }

  // IPFS hash
  if (media.startsWith("Qm") || media.startsWith("bafy")) {
    return `https://ipfs.io/ipfs/${media}`;
  }

  // ipfs:// protocol
  if (media.startsWith("ipfs://")) {
    return media.replace("ipfs://", "https://ipfs.io/ipfs/");
  }

  // Relative path — use base_uri
  if (contractMeta.base_uri) {
    const base = contractMeta.base_uri.endsWith("/")
      ? contractMeta.base_uri
      : `${contractMeta.base_uri}/`;
    return `${base}${media}`;
  }

  return media;
}
```

---

## 4. NFT Collection Summary

```typescript
// NEAR: generate a summary of an NFT collection
interface CollectionSummary {
  contractId: string;
  name: string;
  symbol: string;
  totalSupply: number;
  uniqueOwners: number;
  topOwners: Array<{ ownerId: string; count: number }>;
}

async function getCollectionSummary(
  contractId: string,
  networkId: string = "testnet"
): Promise<CollectionSummary> {
  // Get contract metadata
  const metadata = await getContractMetadata(contractId, networkId);

  // Get all tokens
  const tokens = await enumerateAllNfts(contractId, networkId);

  // Count owners
  const ownerCounts = new Map<string, number>();
  for (const token of tokens) {
    const count = ownerCounts.get(token.owner_id) || 0;
    ownerCounts.set(token.owner_id, count + 1);
  }

  // Sort by count descending
  const topOwners = Array.from(ownerCounts.entries())
    .sort((a, b) => b[1] - a[1])
    .slice(0, 10)
    .map(([ownerId, count]) => ({ ownerId, count }));

  return {
    contractId,
    name: metadata.name,
    symbol: metadata.symbol,
    totalSupply: tokens.length,
    uniqueOwners: ownerCounts.size,
    topOwners,
  };
}
```

---

## 5. NFT Enumeration in Rust (Contract Implementation)

```rust
// NEAR: complete NFT enumeration implementation (NEP-181)
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::{LookupMap, UnorderedMap, UnorderedSet};
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey};

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    TokensPerOwner,
    TokensPerOwnerInner { account_id_hash: Vec<u8> },
    TokensById,
}

#[derive(BorshDeserialize, BorshSerialize, near_sdk::serde::Serialize, Clone)]
#[borsh(crate = "near_sdk::borsh")]
#[serde(crate = "near_sdk::serde")]
pub struct Token {
    pub token_id: String,
    pub owner_id: AccountId,
    pub metadata: TokenMetadata,
}

#[derive(BorshDeserialize, BorshSerialize, near_sdk::serde::Serialize, Clone)]
#[borsh(crate = "near_sdk::borsh")]
#[serde(crate = "near_sdk::serde")]
pub struct TokenMetadata {
    pub title: Option<String>,
    pub description: Option<String>,
    pub media: Option<String>,
}

#[near(contract_state)]
pub struct NftEnumerable {
    pub tokens_per_owner: LookupMap<AccountId, UnorderedSet<String>>,
    pub tokens_by_id: UnorderedMap<String, Token>,
}

#[near]
impl NftEnumerable {
    // --- NEP-181: Enumeration ---

    pub fn nft_total_supply(&self) -> U128 {
        U128(self.tokens_by_id.len() as u128)
    }

    pub fn nft_tokens(&self, from_index: Option<U128>, limit: Option<u64>) -> Vec<Token> {
        let start = from_index.map(|v| v.0 as usize).unwrap_or(0);
        let limit = limit.unwrap_or(50).min(100) as usize; // Cap at 100

        self.tokens_by_id
            .iter()
            .skip(start)
            .take(limit)
            .map(|(_, token)| token)
            .collect()
    }

    pub fn nft_supply_for_owner(&self, account_id: AccountId) -> U128 {
        match self.tokens_per_owner.get(&account_id) {
            Some(set) => U128(set.len() as u128),
            None => U128(0),
        }
    }

    pub fn nft_tokens_for_owner(
        &self,
        account_id: AccountId,
        from_index: Option<U128>,
        limit: Option<u64>,
    ) -> Vec<Token> {
        let token_ids = match self.tokens_per_owner.get(&account_id) {
            Some(set) => set,
            None => return vec![],
        };

        let start = from_index.map(|v| v.0 as usize).unwrap_or(0);
        let limit = limit.unwrap_or(50).min(100) as usize;

        token_ids
            .iter()
            .skip(start)
            .take(limit)
            .filter_map(|id| self.tokens_by_id.get(&id))
            .collect()
    }

    // --- NEP-171: Core (nft_token) ---

    pub fn nft_token(&self, token_id: String) -> Option<Token> {
        self.tokens_by_id.get(&token_id)
    }
}
```
