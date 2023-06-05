# Muon Staking System Overview

This technical document aims to provide developers and auditors with an informative overview of the Muon staking mechanism. It explains the data flow and the interrelationships between different components within the system.

The Muon staking system is designed for Muon nodes that wish to actively participate in the Muon network. These nodes are responsible for crucial network maintenance tasks, such as running Muon apps and implementing the threshold signature scheme (TSS) to issue distributed signatures. For more in-depth information on Muon apps and the threshold signatures scheme, please refer to the [Muon website](https://dev.muon.net/) and the [Chainlink blog](https://blog.chain.link/threshold-signatures-in-chainlink/) respectively.

## Components

The Muon staking system involves two tokens and three key modules. The two tokens used are `PION` and `BondedPION` (`bonPION`), which are discussed in detail [here](https://github.com/muon-protocol/muon-tokenomics-contracts/wiki/PION-and-BondedPION).

The main modules of the Muon staking system are as follows:

1. `MuonNodeStakingUpgradeableV2.sol`
2. `MuonNodeManager.sol`
3. `tss_reward_oracle.js`

In the subsequent sections, we will delve into each of these modules, providing a detailed description of their functionalities and interactions within the Muon staking system.

## MuonNodeStakingUpgradeableV2.sol

The `MuonNodeStakingUpgradeableV2.sol` is the main contract of the Muon staking system. It is a smart contract that manages the staking matters of the Muon nodes. In this contract, each user has a structure with several attributes, including `balance`, `paidReward`, `pendingRewards`, and `paidRewardPerToken`. In this staking contract, each node should stake `bonPION` (i.e. an NFT) that represents a set of underlying tokens whit their respective amounts. 

### Technical Aspects

Within the Muon staking system, several attributes and functions play a crucial role in determining rewards and managing user interactions. Let's explore them in more detail:

1. The `balance` attribute: This attribute represents the value of tokens underlying the NFT that a user has staked. Users receive rewards in proportion to their token balance.

2. The `stakingTokensMultiplier`: The worth of staked `bonPION` tokens is calculated using this multiplier, which indicates the different values of different tokens locked within `bonPION`.

3. The `paidReward` attribute: It indicates the number of rewards that a user has claimed.

4. The `pendingRewards` attribute: This attribute shows the number of unclaimed rewards a user has.

5. The `paidRewardPerToken` attribute: This attribute stores the number of reward tokens that should be assigned to each staking token from the last reward calculation interval for the user.

The `updateReward` modifier is a critical component of the contract. It ensures the maintenance of `rewardPerTokenStored` before any operation that affects rewards, such as adding rewards, staking, or exiting. When invoked with a user's address, it updates the `user.pendingRewards` and `user.paidRewardPerToken` values for that user.

The `earned` function calculates the rewards to be updated in the `pendingRewards` attribute for a user. It is computed as follows:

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

The `rewardPerToken` function calculates the number of reward tokens that should be assigned to each staking token at a given time. The calculation is as follows:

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

In this calculation, `lastUpdateTime` represents the time when `rewardPerTokenStored` was last updated, while `lastTimeRewardApplicable` returns the current timestamp if it falls within the distribution period or the end of the distribution period (`periodFinish`) otherwise. The `rewardRate` denotes the amount of reward to be distributed within a given time unit. It's important to note that `rewardPerToken` and, consequently, `rewardPerTokenStored` increase over time. The term `(rewardPerToken - user.paidRewardPerToken)` indicates the amount of reward a user receives per unit of staking token since the last update.

### How to Stake

To stake a `bonPION` token, follow these steps after registering a Muon node on the Muon network:

1. Call the `addMuonNode` function: This function receives the `bonPION` token and calculates the worth of its underlying tokens to ensure it falls within the allowed range based on the node's tier. The function transfers the `bonPION` token and adds the node to the `MuonNodeManager.sol` contract.

2. Increase staking amount: 
   - (**Optional**) If you want to increase your staking amount, lock more tokens underlying the staked `bonPION`. After that, call the `updateStaking` function, which calculates the current worth of the staked `bonPION`. Note that this function does not modify the registered node in `MuonNodeManager.sol`. 
   - (**Mandatory**) After adding the node and confirming its tier, the user should invoke `updateStaking` to update the `balance`, the `user.paidRewardPerToken`, and the global `rewardPerTokenStored` using the `updateReward` modifier.

3. Distribute rewards: The `distributeRewards` function can be called by the `REWARD_ROLE` to determine the amount of reward that will be distributed over a `REWARD_PERIOD`. If the previous rewarding period is not yet finished, the remaining rewards will also be included for distribution.

4. Withdraw staking amount: If you wish to withdraw your staking amount, first call the `requestExit` function. After a period of time, specified as `exitPendingPeriod`, call the `withdraw` function. The `requestExit` function updates the `user.paidRewardPerToken` and `balance` fields, along with the global `rewardPerTokenStored` using the `updateReward` modifier. It also decreases the `totalStaked` value and deactivates the node in `MuonNodeManager.sol`. Once the `exitPendingPeriod` has passed, calling `withdraw` sets the `user.balance` to 0 and transfers the staked `bonPION` tokens to the user's wallet (`msg.sender` address). Once a node is exited, it cannot be reactivated.

5. Claim rewards: If you have any unclaimed rewards, you can call the `getReward` function to claim them. This function takes the reward `amount`, `paidRewardPerToken`, and a TSS signature from `tss_reward_oracle.js`. It verifies the authenticity of the signature, sets `user.pendingRewards` to 0 and `user.paidRewardPerToken` to `paidRewardPerToken`, and increases `user.paidReward` by the `amount` of rewards. The rewards are then transferred to the user's wallet. Note that you can call the `getReward` function to claim rewards whether or not you have withdrawn your staking amount.

6. Lock and unlock staking tokens: The `lockStake` and `unlockStake` functions can be called by the `REWARD_ROLE` to lock and unlock one's staking tokens.

These are the steps involved in staking within the `MuonNodeStakingUpgradeableV2.sol` component of the Muon staking system.

## MuonNodeManager.sol

In terms of staking, the `MuonNodeManager.sol` contract serves as a complementary contract to the staking system discussed earlier. It defines the `Node` which has the following attributes:

- `id`: This is the identifier for the node.
- `nodeAddress`: This is the public address of the node, which should be unique.
- `stakerAddress`: This is the address of the staker, who is the `msg.sender` of the `addMuonNode` function in the `MuonNodeStakingUpgradeableV2.sol` contract. It should also be unique.
- `peerId`: This is the peer ID in the peer-to-peer (p2p) network.
- `active`: This is a boolean value that indicates whether the node is currently active or not.
- `startTime`: This records the time at which the node was registered.
- `endTime`: This field is used when the node has been deactivated.
- `lastEditTime`: This records the timestamp of the last edit made to the node.

There are two functions associated with this contract: `addNode` and `deactivateNode`. Only the `ADMIN_ROLE` is authorized to call these functions. `addNode` creates a new node and adds it to the nodes map, while `deactivateNode` deactivates a node by setting its `endTime` and `active` attributes to the current timestamp and `false`, respectively.

It should be noted that `MuonNodeManager.sol` is still under review and may undergo further changes.

## tss_reward_oracle.js

As mentioned, `tss_reward_oracle.js` is a Muon app that provides TSS signatures used in the `getReward` function of `MuonNodeStakingUpgradeableV2.sol`. It uses monitored data to determine the availability of Muon nodes and calculate a portion of the reward to be claimed by the staker. This involves reading `user.pendingReward` and calling `rewardPerToken` and `earned` functions of the `MuonNodeStakingUpgradeableV2.sol`. A coefficient is then calculated based on the amount of time a node was online within a given period of time, and this coefficient is multiplied by the `user.pendingReward` or `earned(user)` based on the `node.active` attribute.

The data is then signed using the Muon threshold signatures scheme, which provides additional security measures.