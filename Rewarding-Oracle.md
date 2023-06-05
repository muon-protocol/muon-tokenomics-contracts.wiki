The rewarding oracle is a [Muon app](https://dev.muon.net/) that provides threshold signatures used in the `getReward` function of the staking contract. It uses monitoring service data to determine the availability of the Muon node and calculate the portion of the reward that can be claimed by the staker based on their uptime. 

This involves reading `user.pendingReward` and calling `rewardPerToken` and `earned` functions of the staking contract. A coefficient is then calculated based on the node's uptime within a given period of time. This coefficient is multiplied by the `user.pendingReward` or `earned(user)` based on the `node.active` attribute.

The data is then signed using the Muon threshold signatures scheme, which allows validating the data in a decentralized manner.