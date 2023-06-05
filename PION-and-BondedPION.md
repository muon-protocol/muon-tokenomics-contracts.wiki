# PION and BondedPION

This technical document provides a comprehensive overview of the Muon staking mechanism, detailing the data flow and the interrelationships between its various components. Primarily intended for developers and auditors, the document delves into the intricacies of the Muon staking system.

## What are PION and BondedPION

Muon staking aims to implement a system where NFT tokens can be staked, and rewards are calculated based on the fungible tokens locked within the staked NFTs. 

The Muon staking system is designed for Muon nodes that wish to actively participate in the Muon network. These nodes are responsible for crucial network maintenance tasks, such as running Muon apps and implementing the threshold signature scheme (TSS) to issue distributed signatures. For more in-depth information on Muon apps and the threshold signatures scheme, please refer to the [Muon website](https://dev.muon.net/) and the [Chainlink blog](https://blog.chain.link/threshold-signatures-in-chainlink/) respectively.

The Muon staking system involves two tokens and three key modules. The main modules of the Muon staking system are as follows `MuonNodeStakingUpgradeableV2.sol`, `MuonNodeManager.sol`, and`tss_reward_oracle.js` which are discussed in detail [here](https://github.com/muon-protocol/muon-tokenomics-contracts/wiki/Staking-Contracts).

The main modules of the Muon staking system are as follows:

1. `PION`
2. `BondedPION` (`bonPION`)
 
In the subsequent sections, we will delve into each of these tokens, providing a detailed description of their functionalities.

### PION
The `PION` token is an `ERC20Upgradeable` contract that allows the owner to pause and unpause it. The `bonPION` contract burns `PION` tokens upon approval when they are locked underlying an NFT (`bonPION`).

### bonPION
bonPION is an `ERC721Upgradeable` contract that can be paused and unpaused at the owner's request. It handles the NFTs issued for a user and the corresponding locked tokens associated with those NFTs. There are two types of tokens that can be locked within `bonPION`. The first type is `PION` tokens, which are burned upon being locked by `bonPION` based on the approved locked amount from the user. The second type consists of any other tokens eligible for locking, as specified in the `tokensWhitelist`. These tokens are transferred to the `treasury` address upon locking.

Users have the ability to mint an NFT with no initial value and subsequently lock a desired amount of a specific token or multiple tokens to be represented by the corresponding NFT. It is important to note that these NFTs cannot be transferred to any address except those listed in the `transferWhitelist`. Additionally, there is a `mintAndLock` function that combines the minting and locking processes into a single transaction.

bonPION allows users to merge the tokens underlying two NFTs. In this scenario, one NFT is burned, and the other NFT represents the combined locked tokens. bonPION also facilitates the splitting (i.e., `split` function) of locked tokens underlying an NFT into two separate NFTs. This process involves issuing a new NFT and transferring a portion of the locked tokens, as determined by the user, to underlie the new NFT.