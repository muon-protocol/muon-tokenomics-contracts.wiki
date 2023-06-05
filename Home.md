# Muon Staking System Overview

This technical document aims to provide developers and auditors with an informative overview of the Muon staking mechanism. It explains the data flow and the interrelationships between different components within the system.

The Muon staking system is designed for Muon nodes that wish to actively participate in the Muon network. These nodes are responsible for crucial network maintenance tasks, such as running Muon apps and implementing the threshold signature scheme (TSS) to issue distributed signatures. For more in-depth information on Muon apps and the threshold signatures scheme, please refer to the [Muon website](https://dev.muon.net/) and the [Chainlink blog](https://blog.chain.link/threshold-signatures-in-chainlink/) respectively.

The system utilizes two tokens, namely `PION` and `BondedPION`, and relies on three essential modules: `MuonNodeStakingUpgradeableV2.sol`, `MuonNodeManager.sol`, and `tss_reward_oracle.js`. For more detailed information about `PION` and `bonPION`, please refer to [here](). Additional details about the remaining modules can be found [here]().