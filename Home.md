# Overview
The Muon staking system is used for adding nodes to the Muon oracle network. The nodes are responsible for processing the requests sent to the [Muon apps](https://dev.muon.net/) and returning the response with a [threshold signature](https://github.com/muon-protocol/muon-threshold-signature).

The system is made up of two tokens and four essential modules: 
- [Overview](#overview)
- [Token and Bonded Token](#token-and-bonded-token)
  - [Token](#token)
  - [BondedToken](#bondedtoken)
- [Staking Contract](#staking-contract)
  - [Attributes](#attributes)
  - [Modifiers and View Functions](#modifiers-and-view-functions)
  - [Functions](#functions)
- [Booster](#booster)
- [Node Manager](#node-manager)
- [Rewarding Oracle](#rewarding-oracle)


# Token and Bonded Token
`Token` is the actual governance token of Muon and has market value; that is, it can be traded. When someone is about to run a node, this token should be locked in an NFT called `BondedToken`. The user can then stake the NFT to run a node and collect the rewards in `Token`. Node operators can claim their rewards and trade them. They can also unstake their NFTs but cannot unlock the underlying tokens and trade them until further notice.    

The system is intentionally designed to encapsulate the `Token` in the `BondedToken` and use the `BondedToken` for staking instead of the `Token` to ensure the security of the `Token` and its market is independent of the staking contract. Minting of the `Token` is also limited and the staking contract does not directly call it, but it only distributes tokens that a minter contract with a pre-defined weekly amount creates.

In ALICE Testnet, Pioneer canary network and Muon Mainnet, these two tokens are inherited and corresponding tokens with the network's name are created.

## Token
`Token` is an `ERC20Upgradeable` contract that allows the owner to pause and unpause it. When `Token` is locked as the underlying asset of `BondedToken` NFT,  it is burned upon approval.

## BondedToken
`BondedToken` is an `ERC721Upgradeable` contract that can be paused and unpaused at the owner's request. It represents the NFTs issued for node operators and the corresponding locked tokens associated with those NFTs. There are two types of tokens that can be locked within `BondedToken`. The first type is `Token`, which are burned upon being locked by `BondedToken` based on the approved locked amount from the operator. The second type consists of any other tokens eligible for locking, such as LP tokens, as specified in the `tokensWhitelist`. These tokens are transferred to the `treasury` address upon locking.

Users have the ability to `mint` an NFT with no initial value and subsequently `lock` a desired amount of a specific token or multiple tokens to be represented by the corresponding NFT. Additionally, there is a `mintAndLock` function that combines the minting and locking processes into a single transaction.

# Staking Contract

The `MuonNodeStakingUpgradeableV2.sol` is the main contract that enables node operators to stake `BondedToken`to run nodes and earn the rewards in `Token`.  In the staking contract, each user has a structure with several attributes and functions that play a crucial role in determining rewards and managing user interactions. 

## Attributes 

 1. `balance`: This attribute represents the value of tokens underlying the NFT that a user has staked. Users receive rewards in proportion to this balance.

 2. `stakingTokensMultiplier`: The value of staked `BondedToken` is calculated using this multiplier, which indicates the different values of different tokens locked within `BondedToken`.

 3. `paidReward`: It indicates the amount of rewards that a user has claimed.

 4. `pendingRewards`: This attribute shows the amount of unclaimed rewards a user has.

 5. `paidRewardPerToken`: This attribute stores the number of reward tokens that should be assigned to each staked token from the last reward calculation interval for the user.
 
## Modifiers and View Functions


 1. `updateReward`: This modifier is a critical component of the contract. It ensures the maintenance of `rewardPerTokenStored` before any operation that affects rewards, such as adding rewards, staking, or exiting. When invoked with a user's address, it updates the `user.pendingRewards` and `user.paidRewardPerToken` values for that user.
 
 2. `earned`: This function calculates the rewards to be updated in the `pendingRewards` attribute for a user. It is computed as follows:

$$
    \text{earned} =
        \begin{cases}
            \begin{split}
                &\text{user.balance}\\
                &\ \ \times(\text{rewardPerToken} - \text{user.paidRewardPerToken})\\
                &\ \ +\text{user.pendingRewards}
            \end{split} & \text{if node is active}
            \\
            \\
            0 & \text{O.W.}
        \end{cases}
$$
 
 3. `rewardPerToken`: This function calculates the number of reward tokens that should be assigned to each staked token at a given time. The calculation is as follows:

$$
    \text{rewardPerToken} =
        \begin{cases}
            \text{rewardPerTokenStored} & \text{if totalStaked} = 0 \\
            \\
            \begin{split}
                &(\text{lastTimeRewardApplicable} - \text{lastUpdateTime})\\
                &\ \  \times \frac{\text{rewardRatetotalStake}}{\text{totalStake}}\\
                &\ \  +\text{rewardPerTokenStored}
            \end{split} & \text{O.W}
        \end{cases}
$$

In this calculation, `lastUpdateTime` represents the time when `rewardPerTokenStored` was last updated, while `lastTimeRewardApplicable` returns the current timestamp if it falls within the distribution period or the end of the distribution period (`periodFinish`) otherwise. The `rewardRate` denotes the amount of reward to be distributed within a given time unit. It is important to note that `rewardPerToken` and, consequently, `rewardPerTokenStored` increase over time. The term `(rewardPerToken - user.paidRewardPerToken)` indicates the amount of reward a user receives per unit of staking token since the last update.

## Functions

To stake a `BondedToken`, follow these steps after registering a Muon node on the Muon network:

1. **Adding a node:**  The `addMuonNode` function receives the `BondedToken` and calculates the value of its underlying tokens to ensure it falls within the allowed range based on the node's tier. The function transfers the `BondedToken` to the staking contract and adds the node to the `MuonNodeManager.sol` contract.

2. **Increasing the staked amount:** 
   - (**Optional**) If you want to increase your staking amount, lock more tokens into the `BondedToken` and call the `updateStaking` function, which recalculates the current value of the staked `BondedToken`. Note that this function does not modify the registered node in `MuonNodeManager.sol`. 
   - (**Mandatory**) After adding the node and confirming its tier, the user should invoke `updateStaking` to update the `balance`, the `user.paidRewardPerToken`, and the global `rewardPerTokenStored` using the `updateReward` modifier.

3. **Distributing rewards:** The `distributeRewards` function can be called by the `REWARD_ROLE` to determine the amount of reward that will be distributed over a `REWARD_PERIOD`. If the previous rewarding period is not yet finished, the remaining rewards will also be included for distribution.

4. **Withdrawing the staked amount:** If a node operator wishes to withdraw the staked amount, they should first call the `requestExit` function. After a period of time, specified as `exitPendingPeriod`, the `withdraw` function can be called. The `requestExit` function updates the `user.paidRewardPerToken` and `balance` fields, along with the global `rewardPerTokenStored` using the `updateReward` modifier. It also decreases the `totalStaked` value and deactivates the node in the node manager. Once the `exitPendingPeriod` has passed, calling `withdraw` sets the `user.balance` to `0` and transfers the staked `BondedToken`  to the user's wallet (`msg.sender` address). Once a node is exited, it cannot be reactivated.

5. **Claiming rewards:** If an operator has any unclaimed rewards, they can call the `getReward` function to claim them. This function takes the reward `amount`, `paidRewardPerToken`, and a threshold signature from the rewarding oracle. It verifies the authenticity of the signature, sets `user.pendingRewards` to `0` and `user.paidRewardPerToken` to `paidRewardPerToken`, and increases `user.paidReward` by the `amount` of rewards. The rewards are then transferred to the operator's wallet. Note that the `getReward` function can be called to claim rewards regardless of whether or not the staked amount has been withdrawn.

6. **Locking and unlocking staked tokens:** The `lockStake` and `unlockStake` functions can be called by the `REWARD_ROLE` to lock and unlock one's staked tokens.
It is important to note that for the time being the transferring of the NFTs is disabled except to/from the addresses listed in the `transferWhitelist`. This is  done so that the NFTs are not traded but can be staked, unstaked, minted or burned.  

`BondedToken` allows users to merge two NFTs. In this scenario, the source NFT is burned, and the destination NFT will represent the combined underlying locked tokens. `BondedToken` also facilitates the splitting of an NFT into two separate ones. This process involves issuing a new NFT and transferring a portion of the locked tokens, determined by the user, to underlie the new NFT.

# Booster

In addition to the staking contract, we have implemented a specific contract called `booster.sol` that allows users to multiply their staked `Token` amount. Within this contract, there is a crucial attribute named `boostValue` that determines the multiplier applied to each user's staked amount.

Consider a scenario where a user has already locked $100 worth of `Token`. In this case, the user can provide the booster with up to $100 worth of USDC. The contract will then mint up to $100 worth of `Token` and add it as liquidity to the `Token-USDC` pool. As a reward, it will mint twice the amount of `Token` that the user added to the pool (if `boostValue` is set to 2) and lock it for the user.

# Node Manager

The node manager contract serves as a complementary contract to the staking system. The node manager acts as on-chain storage of nodes for the Muon network; each node reads other nodes' data from it.  

This contract defines the `Node` which has the following attributes:

- `id`: This is the identifier for the node.
- `nodeAddress`: This is the public address of the node which should be unique.
- `stakerAddress`: This is the address of the staker who is the `msg.sender` of the `addMuonNode` function in the staking contract. It should also be unique.
- `peerId`: This is the peer ID of the node in the peer-to-peer (p2p) network.
- `active`: This is a boolean value that indicates whether the node is currently active or not.
- `startTime`: This records the time at which the node was registered.
- `endTime`: This field is used when the node has been deactivated.
- `lastEditTime`: This records the timestamp of the last edit made to the node.

There are two functions associated with this contract: `addNode` and `deactivateNode`. Only the `ADMIN_ROLE` is authorized to call these functions. `addNode` creates a new node and adds it to the nodes map, while `deactivateNode` deactivates a node by setting its `endTime` and `active` attributes to the current timestamp and `false`, respectively.

It should be noted that `MuonNodeManager.sol` is still under review and may undergo further changes.

# Rewarding Oracle

The rewarding oracle is a [Muon app](https://dev.muon.net/) that provides threshold signatures used in the `getReward` function of the staking contract. It uses monitoring service data to determine the availability of the Muon node and calculate the portion of the reward that can be claimed by the staker based on their uptime. 

This involves reading `user.pendingReward` and calling `rewardPerToken` and `earned` functions of the staking contract. A coefficient is then calculated based on the node's uptime within a given period of time. This coefficient is multiplied by the `user.pendingReward` or `earned(user)` based on the `node.active` attribute.

The data is then signed using the Muon threshold signatures scheme, which allows validating the data in a decentralized manner.