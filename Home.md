[[/images/centrality.png|centrality]]

CENNZnet is a public blockchain based on Proof of Stake (PoS) consensus built on top of the [Plug](https://github.com/plugblockchain/plug-blockchain/) framework.

The PoS algorithm facilitates fairness compared to the widely used Proof of Work algorithm through a process of staking.

It also allows CENNZ holders to participate in the process of staking and get rewarded for it.
CENNZnet implements a decentralised currency exchange (CENNZX), fully managed by users, providing spot price trades and integrated multi-currecy fee pyament.

Decentralized applications (DApps) built on CENNZnet can seamlessly interact with the users of other DApps and the application services can be (1) delegated and (2) permissioned through proprietary [Doughnut](https://github.com/cennznet/doughnut-rs) protocol.

# Resources

- Getting Started
    - [Installing Dependencies](Installing-Dependencies)
    - [Accounts and Keypairs](Accounts-and-Keypairs)
    - [Running a Full Node](Running-a-Full-Node)
    - [Docker Images](https://hub.docker.com/r/cennznet/cennznet/tags)
    - [Interact with CENNZnet using the API](Interact-with-CENNZnet--using-the-API)
    - [Interact with CENNZnet using the UI](Exploring-the-CENNZnet-UI)
- Features
    - [CENNZX Exchange](CENNZX-Exchange)
    - [Sylo Runtime Modules](Sylo-Runtime-Modules)
- Developer
    - [Release Notes](Release-Notes)
    - [Repository Relationships](Repository-Relationships)
    - [Making a New Release](Making-a-New-Release)
- Reference
    - [Javascript API](https://github.com/cennznet/api.js/blob/develop/README.md)
    - [Extrinsics](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/extrinsics.md)
    - [Storage](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/storage.md)
    - [RPC](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/rpc.md)
    - [Constants](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/constants.md)
    - [Events](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/events.md)
    - [Errors](https://github.com/cennznet/api.js/blob/develop/docs/cennznet/errors.md)
    - [Transaction Error Codes](Transaction-Error-Codes)
    - [Developer API cheatsheet](https://github.com/cennznet/cennznet/wiki/Developer-API-Cheatsheet)

# Quick Start

Start a full node named `my-node` and connect it to the CENNZnet MainNet:
```bash
# via docker
$ docker run cennznet/cennznet:1.2.0 \
    --chain=/cennznet/genesis/azalea.raw.json \
    --name=my-node \
    --telemetry-url 'ws://cennznet-telemetry.centrality.me:1024 0'

# via source
git clone https://github.com/cennznet/cennznet && git checkout release/1.2.0
cd cennznet && cargo build --release
./target/release/cennznet \
    --chain=./genesis/azalea.raw.json \
    --name=my-node \
    --telemetry-url 'ws://cennznet-telemetry.centrality.me:8000/submit 0'
```

Check `my-node` is running [here](http://cennznet-telemetry.centrality.me/#/CENNZnet%20Azalea).

*For more details on running a node, look at [Running a Full Node](Running-a-Full-Node).*
