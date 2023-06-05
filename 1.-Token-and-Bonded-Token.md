`Token` is the actual governance token of Muon and has market value; that is, it can be traded. When someone is about to run a node, this token should be locked in an NFT called `BondedToken`. The user can then stake the NFT to run a node and collect the rewards in `Token`. Node operators can claim their rewards and trade them. They can also unstake their NFTs but cannot unlock the underlying tokens and trade them until further notice.    
In ALICE Testnet, Pioneer canary network and Muon Mainnet, these two tokens are inherited and corresponding tokens with the name of the network are created.

# Token
`Token` is an `ERC20Upgradeable` contract that allows the owner to pause and unpause it. When `Token` is locked as the underlying asset of `BondedToken` NFT,  it is burned upon approval.

# BondedToken
`BondedToken` is an `ERC721Upgradeable` contract that can be paused and unpaused at the owner's request. It represents the NFTs issued for node operators and the corresponding locked tokens associated with those NFTs. There are two types of tokens that can be locked within `BondedToken`. The first type is `Token`, which are burned upon being locked by `BondedToken` based on the approved locked amount from the operator. The second type consists of any other tokens eligible for locking, such as LP tokens, as specified in the `tokensWhitelist`. These tokens are transferred to the `treasury` address upon locking.

Users have the ability to `mint` an NFT with no initial value and subsequently `lock` a desired amount of a specific token or multiple tokens to be represented by the corresponding NFT. Additionally, there is a `mintAndLock` function that combines the minting and locking processes into a single transaction.

It is important to note that for the time being the transferring of the NFTs is disabled except to/from the addresses listed in the `transferWhitelist`. This is  done so that the NFTs are not traded but can be staked, unstaked, minted or burned.  

`BondedToken` allows users to merge two NFTs. In this scenario, the source NFT is burned, and the destination NFT will represent the combined underlying locked tokens. `BondedToken` also facilitates the splitting of an NFT into two separate ones. This process involves issuing a new NFT and transferring a portion of the locked tokens, determined by the user, to underlie the new NFT.