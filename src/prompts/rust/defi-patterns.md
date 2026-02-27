# DeFi Pattern Prompts — Rust (`near-sdk` v5.x)

Copilot-optimized prompts for DeFi patterns: token swaps, staking pools, and vault contracts.

---

## 1. Simple Token Swap Pool

```rust
// NEAR: AMM token swap pool with constant-product formula (x * y = k)
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::LookupMap;
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey, PanicOnDefault, Promise, NearToken, Gas};

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    Shares,
}

#[near(contract_state)]
#[derive(PanicOnDefault)]
pub struct SwapPool {
    pub owner_id: AccountId,
    pub token_a: AccountId,
    pub token_b: AccountId,
    pub reserve_a: u128,
    pub reserve_b: u128,
    pub total_shares: u128,
    pub shares: LookupMap<AccountId, u128>,
    pub fee_numerator: u128,   // e.g. 3
    pub fee_denominator: u128, // e.g. 1000 → 0.3% fee
}

#[near]
impl SwapPool {
    #[init]
    pub fn new(
        owner_id: AccountId,
        token_a: AccountId,
        token_b: AccountId,
        fee_numerator: u128,
        fee_denominator: u128,
    ) -> Self {
        Self {
            owner_id,
            token_a,
            token_b,
            reserve_a: 0,
            reserve_b: 0,
            total_shares: 0,
            shares: LookupMap::new(StorageKey::Shares),
            fee_numerator,
            fee_denominator,
        }
    }

    /// Calculate output amount using constant-product formula with fee.
    pub fn get_amount_out(&self, amount_in: U128, token_in: AccountId) -> U128 {
        let (reserve_in, reserve_out) = if token_in == self.token_a {
            (self.reserve_a, self.reserve_b)
        } else {
            (self.reserve_b, self.reserve_a)
        };

        assert!(reserve_in > 0 && reserve_out > 0, "Pool has no liquidity");

        let amount_in = amount_in.0;
        let amount_in_with_fee =
            amount_in * (self.fee_denominator - self.fee_numerator);
        let numerator = amount_in_with_fee * reserve_out;
        let denominator = reserve_in * self.fee_denominator + amount_in_with_fee;

        U128(numerator / denominator)
    }

    /// Get current pool reserves.
    pub fn get_pool_info(&self) -> PoolInfo {
        PoolInfo {
            token_a: self.token_a.clone(),
            token_b: self.token_b.clone(),
            reserve_a: U128(self.reserve_a),
            reserve_b: U128(self.reserve_b),
            total_shares: U128(self.total_shares),
            fee: format!("{}/{}", self.fee_numerator, self.fee_denominator),
        }
    }
}

#[derive(near_sdk::serde::Serialize)]
#[serde(crate = "near_sdk::serde")]
pub struct PoolInfo {
    pub token_a: AccountId,
    pub token_b: AccountId,
    pub reserve_a: U128,
    pub reserve_b: U128,
    pub total_shares: U128,
    pub fee: String,
}
```

---

## 2. Swap Execution via ft_on_transfer

```rust
// NEAR: handle incoming ft_transfer_call for token swaps
#[near]
impl SwapPool {
    /// Called by ft_transfer_call when tokens arrive. Executes the swap.
    pub fn ft_on_transfer(
        &mut self,
        sender_id: AccountId,
        amount: U128,
        msg: String,
    ) -> U128 {
        let token_in = env::predecessor_account_id();
        assert!(
            token_in == self.token_a || token_in == self.token_b,
            "Unknown token"
        );

        // msg should contain: "swap" or "add_liquidity"
        match msg.as_str() {
            "swap" => {
                let amount_out = self.get_amount_out(amount, token_in.clone());
                assert!(amount_out.0 > 0, "Insufficient output amount");

                // Update reserves
                if token_in == self.token_a {
                    self.reserve_a += amount.0;
                    self.reserve_b -= amount_out.0;
                } else {
                    self.reserve_b += amount.0;
                    self.reserve_a -= amount_out.0;
                }

                // Transfer output tokens to sender
                let token_out = if token_in == self.token_a {
                    self.token_b.clone()
                } else {
                    self.token_a.clone()
                };
                Promise::new(token_out).function_call(
                    "ft_transfer".to_string(),
                    near_sdk::serde_json::json!({
                        "receiver_id": sender_id,
                        "amount": amount_out,
                    })
                    .to_string()
                    .into_bytes(),
                    NearToken::from_yoctonear(1),
                    Gas::from_tgas(15),
                );

                U128(0) // All tokens consumed
            }
            _ => {
                env::log_str("Unknown msg — refunding tokens");
                amount // Return all tokens (refund)
            }
        }
    }
}
```

---

## 3. Staking Pool

```rust
// NEAR: staking pool contract — stake NEAR, earn rewards, unstake with delay
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::LookupMap;
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey, PanicOnDefault, Promise, NearToken};

const UNSTAKE_DELAY_EPOCHS: u64 = 4;

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    Stakers,
}

#[derive(BorshDeserialize, BorshSerialize)]
#[borsh(crate = "near_sdk::borsh")]
pub struct StakerInfo {
    pub staked_balance: u128,
    pub unstaked_balance: u128,
    pub unstake_available_epoch: u64,
    pub reward_debt: u128,
}

#[near(contract_state)]
#[derive(PanicOnDefault)]
pub struct StakingPool {
    pub owner_id: AccountId,
    pub total_staked: u128,
    pub reward_per_share: u128, // Scaled by 1e24
    pub stakers: LookupMap<AccountId, StakerInfo>,
}

#[near]
impl StakingPool {
    #[init]
    pub fn new(owner_id: AccountId) -> Self {
        Self {
            owner_id,
            total_staked: 0,
            reward_per_share: 0,
            stakers: LookupMap::new(StorageKey::Stakers),
        }
    }

    /// Stake attached NEAR tokens.
    #[payable]
    pub fn stake(&mut self) {
        let account_id = env::predecessor_account_id();
        let amount = env::attached_deposit().as_yoctonear();
        assert!(amount > 0, "Must stake a positive amount");

        let mut staker = self.stakers.get(&account_id).unwrap_or(StakerInfo {
            staked_balance: 0,
            unstaked_balance: 0,
            unstake_available_epoch: 0,
            reward_debt: 0,
        });

        // Harvest pending rewards before updating stake
        let pending = self.calculate_pending(&staker);
        if pending > 0 {
            staker.unstaked_balance += pending;
        }

        staker.staked_balance += amount;
        staker.reward_debt = staker.staked_balance * self.reward_per_share / 1_000_000_000_000_000_000_000_000;
        self.stakers.insert(&account_id, &staker);
        self.total_staked += amount;

        env::log_str(&format!("{} staked {} yoctoNEAR", account_id, amount));
    }

    /// Request unstake — tokens available after UNSTAKE_DELAY_EPOCHS.
    pub fn unstake(&mut self, amount: U128) {
        let account_id = env::predecessor_account_id();
        let mut staker = self.stakers.get(&account_id).expect("Not staked");
        assert!(staker.staked_balance >= amount.0, "Insufficient staked balance");

        // Harvest pending rewards
        let pending = self.calculate_pending(&staker);
        if pending > 0 {
            staker.unstaked_balance += pending;
        }

        staker.staked_balance -= amount.0;
        staker.unstaked_balance += amount.0;
        staker.unstake_available_epoch = env::epoch_height() + UNSTAKE_DELAY_EPOCHS;
        staker.reward_debt = staker.staked_balance * self.reward_per_share / 1_000_000_000_000_000_000_000_000;
        self.stakers.insert(&account_id, &staker);
        self.total_staked -= amount.0;
    }

    /// Withdraw unstaked tokens after the delay period.
    pub fn withdraw(&mut self) -> Promise {
        let account_id = env::predecessor_account_id();
        let mut staker = self.stakers.get(&account_id).expect("Not staked");
        assert!(
            env::epoch_height() >= staker.unstake_available_epoch,
            "Unstake delay not elapsed"
        );
        assert!(staker.unstaked_balance > 0, "Nothing to withdraw");

        let amount = staker.unstaked_balance;
        staker.unstaked_balance = 0;
        self.stakers.insert(&account_id, &staker);

        Promise::new(account_id).transfer(NearToken::from_yoctonear(amount))
    }

    /// View: get staker info.
    pub fn get_staker_info(&self, account_id: AccountId) -> Option<StakerInfoView> {
        self.stakers.get(&account_id).map(|s| StakerInfoView {
            staked_balance: U128(s.staked_balance),
            unstaked_balance: U128(s.unstaked_balance),
            unstake_available_epoch: s.unstake_available_epoch,
            pending_rewards: U128(self.calculate_pending(&s)),
        })
    }

    fn calculate_pending(&self, staker: &StakerInfo) -> u128 {
        if self.reward_per_share == 0 || staker.staked_balance == 0 {
            return 0;
        }
        staker.staked_balance * self.reward_per_share / 1_000_000_000_000_000_000_000_000 - staker.reward_debt
    }
}

#[derive(near_sdk::serde::Serialize)]
#[serde(crate = "near_sdk::serde")]
pub struct StakerInfoView {
    pub staked_balance: U128,
    pub unstaked_balance: U128,
    pub unstake_available_epoch: u64,
    pub pending_rewards: U128,
}
```

---

## 4. Vault Pattern (Deposit & Withdraw)

```rust
// NEAR: vault contract — deposit FT tokens, track shares, withdraw proportionally
use near_sdk::borsh::{BorshDeserialize, BorshSerialize};
use near_sdk::collections::LookupMap;
use near_sdk::json_types::U128;
use near_sdk::{env, near, AccountId, BorshStorageKey, PanicOnDefault, Promise, NearToken, Gas};

#[derive(BorshSerialize, BorshStorageKey)]
#[borsh(crate = "near_sdk::borsh")]
enum StorageKey {
    UserShares,
}

#[near(contract_state)]
#[derive(PanicOnDefault)]
pub struct Vault {
    pub underlying_token: AccountId,
    pub total_shares: u128,
    pub total_deposited: u128,
    pub user_shares: LookupMap<AccountId, u128>,
}

#[near]
impl Vault {
    #[init]
    pub fn new(underlying_token: AccountId) -> Self {
        Self {
            underlying_token,
            total_shares: 0,
            total_deposited: 0,
            user_shares: LookupMap::new(StorageKey::UserShares),
        }
    }

    /// Handle deposit via ft_transfer_call. Mints vault shares proportionally.
    pub fn ft_on_transfer(
        &mut self,
        sender_id: AccountId,
        amount: U128,
        #[allow(unused)] msg: String,
    ) -> U128 {
        assert_eq!(
            env::predecessor_account_id(),
            self.underlying_token,
            "Only accepts the underlying token"
        );

        let shares = if self.total_shares == 0 || self.total_deposited == 0 {
            amount.0
        } else {
            amount.0 * self.total_shares / self.total_deposited
        };
        assert!(shares > 0, "Deposit too small");

        let current = self.user_shares.get(&sender_id).unwrap_or(0);
        self.user_shares.insert(&sender_id, &(current + shares));
        self.total_shares += shares;
        self.total_deposited += amount.0;

        env::log_str(&format!(
            "{} deposited {}, received {} shares",
            sender_id, amount.0, shares
        ));

        U128(0) // All tokens consumed
    }

    /// Withdraw underlying tokens by burning vault shares.
    pub fn withdraw(&mut self, shares: U128) -> Promise {
        let account_id = env::predecessor_account_id();
        let user_balance = self.user_shares.get(&account_id).expect("No shares");
        assert!(user_balance >= shares.0, "Insufficient shares");

        let withdraw_amount = shares.0 * self.total_deposited / self.total_shares;
        assert!(withdraw_amount > 0, "Nothing to withdraw");

        self.user_shares.insert(&account_id, &(user_balance - shares.0));
        self.total_shares -= shares.0;
        self.total_deposited -= withdraw_amount;

        // Transfer underlying tokens back to user
        Promise::new(self.underlying_token.clone()).function_call(
            "ft_transfer".to_string(),
            near_sdk::serde_json::json!({
                "receiver_id": account_id,
                "amount": U128(withdraw_amount),
            })
            .to_string()
            .into_bytes(),
            NearToken::from_yoctonear(1),
            Gas::from_tgas(15),
        )
    }

    /// View: how many underlying tokens a share amount is worth.
    pub fn share_price(&self, shares: U128) -> U128 {
        if self.total_shares == 0 {
            return U128(0);
        }
        U128(shares.0 * self.total_deposited / self.total_shares)
    }

    /// View: user's share balance and underlying value.
    pub fn get_user_info(&self, account_id: AccountId) -> UserInfo {
        let shares = self.user_shares.get(&account_id).unwrap_or(0);
        let value = if self.total_shares > 0 {
            shares * self.total_deposited / self.total_shares
        } else {
            0
        };
        UserInfo {
            shares: U128(shares),
            underlying_value: U128(value),
        }
    }
}

#[derive(near_sdk::serde::Serialize)]
#[serde(crate = "near_sdk::serde")]
pub struct UserInfo {
    pub shares: U128,
    pub underlying_value: U128,
}
```

---

## Comment Triggers for DeFi Development

```rust
// NEAR: AMM swap pool with constant-product formula
// NEAR: staking pool with epoch-based unstake delay
// NEAR: vault contract with proportional share minting
// NEAR: handle ft_on_transfer for token deposits
// TODO: implement swap with slippage protection
// TODO: add liquidity provision with LP token minting
/// @dev Constant product: x * y = k, fee deducted from input
/// @dev Vault shares: shares = deposit * total_shares / total_deposited
```
