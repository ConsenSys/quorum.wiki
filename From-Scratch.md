## Getting started from scratch
### Quorum with Raft consensus
1. Build Quorum as described in the [[getting set up|Getting Set Up]] section. Ensure that PATH contains geth and bootnode
2. Create a working directory which will be the base for the new node(s) and change into it
3. Generate one or more accounts for this node using `geth --datadir new-node-1 account new` and take down the account address. A funded account may be required depending what you are trying to accomplish
4. Create a genesis.json file see example [here](https://github.com/jpmorganchase/quorum-examples/blob/master/examples/7nodes/genesis.json). The `alloc` field should be pre-populated with the account you generated at previous step
5. Generate node key `bootnode --genkey=nodekey` and copy it into datadir
6. Execute `bootnode --nodekey=new-node-1/nodekey --writeaddress` and take note of the displayed output. This is new nodes enode id
7. Create a file called static-nodes.json and edit it to match this [example](https://github.com/jpmorganchase/quorum-examples/blob/master/examples/7nodes/permissioned-nodes.json). Your file should contain a single line for your node with your enode's id and the ports you are going to use for devp2p and raft. Ensure that this file is in your nodes data directory
8. Initialize new node with `geth --datadir new-node-1 init genesis.json`
9. Start your node and send into background with `PRIVATE_CONFIG=ignore nohup geth --datadir new-node-1 --nodiscover --verbosity 5 --networkid 31337 --raft --raftport 50000 --rpc --rpcaddr 0.0.0.0 --rpcport 22000 --rpcapi admin,db,eth,debug,miner,net,shh,txpool,personal,web3,quorum,raft --emitcheckpoints --port 21000 2>>node.log &`

Your node is now operational and you may attach to it with `geth attach new-node-1/geth.ipc`

### Quorum with Istanbul BFT consensus


### Quorum with Clique consensus


### Adding privacy transaction manager
#### Tessera

#### Constellation
1. Build Quorum and install a private transaction manager (constellation or tessera) as described in the [[getting set up|Getting Set Up]] section. Ensure that PATH contains geth, bootnode, and constellation-node. Ensure that PATH contains the binaries.
2. Generate new constellation key with `constellation-node --generatekeys=new-node-1`
3. Start your constellation node and send it into background with `constellation-node --url=https://127.0.0.1:9001/ --port=9001 --workdir=. --socket=tm.ipc --publickeys=new-node-1.pub --privatekeys=new-node-1.key --othernodes=https://127.0.0.1:9001/ >> constellation.log 2>&1 &`
4. Start your node and send into background with `PRIVATE_CONFIG=tm.ipc nohup geth --datadir new-node-1 --nodiscover --verbosity 5 --networkid 31337 --raft --raftport 50000 --rpc --rpcaddr 0.0.0.0 --rpcport 22000 --rpcapi admin,db,eth,debug,miner,net,shh,txpool,personal,web3,quorum,raft --emitcheckpoints --port 21000 2>>node.log &`

Your node is now operational and you may attach to it with `geth attach new-node-1/geth.ipc` your node is now able to send and receive private transactions, advertised constellation node key will be in the `new-node-1.pub` file.