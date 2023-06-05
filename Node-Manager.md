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
