The `MuonNodeStakingUpgradeableV2.sol` is the main contract that enables node operators to stake `BondedToken`to run nodes and earn the rewards in `Token`.  In the staking contract, each user has a structure with several attributes and functions that play a crucial role in determining rewards and managing user interactions. 

# Attributes 

 1. `balance`: This attribute represents the value of tokens underlying the NFT that a user has staked. Users receive rewards in proportion to this balance.

 2. `stakingTokensMultiplier`: The value of staked `BondedToken` is calculated using this multiplier, which indicates the different values of different tokens locked within `BondedToken`.

 3. `paidReward`: It indicates the amount of rewards that a user has claimed.

 4. `pendingRewards`: This attribute shows the amount of unclaimed rewards a user has.

 5. `paidRewardPerToken`: This attribute stores the number of reward tokens that should be assigned to each staked token from the last reward calculation interval for the user.
 
# Modifiers and View Functions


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

# Functions

To stake a `BondedToken`, follow these steps after registering a Muon node on the Muon network:

1. **Adding a node:**  The `addMuonNode` function receives the `BondedToken` and calculates the value of its underlying tokens to ensure it falls within the allowed range based on the node's tier. The function transfers the `BondedToken` to the staking contract and adds the node to the `MuonNodeManager.sol` contract.

2. **Increasing the staked amount:** 
   - (**Optional**) If you want to increase your staking amount, lock more tokens into the `BondedToken` and call the `updateStaking` function, which recalculates the current value of the staked `BondedToken`. Note that this function does not modify the registered node in `MuonNodeManager.sol`. 
   - (**Mandatory**) After adding the node and confirming its tier, the user should invoke `updateStaking` to update the `balance`, the `user.paidRewardPerToken`, and the global `rewardPerTokenStored` using the `updateReward` modifier.

3. **Distributing rewards:** The `distributeRewards` function can be called by the `REWARD_ROLE` to determine the amount of reward that will be distributed over a `REWARD_PERIOD`. If the previous rewarding period is not yet finished, the remaining rewards will also be included for distribution.

4. **Withdrawing the staked amount:** If a node operator wishes to withdraw the staked amount, they should first call the `requestExit` function. After a period of time, specified as `exitPendingPeriod`, the `withdraw` function can be called. The `requestExit` function updates the `user.paidRewardPerToken` and `balance` fields, along with the global `rewardPerTokenStored` using the `updateReward` modifier. It also decreases the `totalStaked` value and deactivates the node in the node manager. Once the `exitPendingPeriod` has passed, calling `withdraw` sets the `user.balance` to `0` and transfers the staked `BondedToken`  to the user's wallet (`msg.sender` address). Once a node is exited, it cannot be reactivated.

5. **Claiming rewards:** If an operator has any unclaimed rewards, they can call the `getReward` function to claim them. This function takes the reward `amount`, `paidRewardPerToken`, and a threshold signature from the rewarding oracle. It verifies the authenticity of the signature, sets `user.pendingRewards` to `0` and `user.paidRewardPerToken` to `paidRewardPerToken`, and increases `user.paidReward` by the `amount` of rewards. The rewards are then transferred to the operator's wallet. Note that the `getReward` function can be called to claim rewards regardless of whether or not the staked amount has been withdrawn.

6. **Locking and unlocking staked tokens:** The `lockStake` and `unlockStake` functions can be called by the `REWARD_ROLE` to lock and unlock one's staked tokens.