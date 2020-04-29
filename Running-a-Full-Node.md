## Using Docker

Make sure Docker daemon is installed (see [here](Installing-Dependencies#Docker)) and running.

Then run a CENNZnet full node:

```console
$ docker run cennznet/cennznet:1.0.0 \
    --chain=azalea \
    --name=<NODE_NAME> \
    --telemetry-url=ws://telemetry.polkadot.io:1024
```

Check its status on telemetry:
https://telemetry.polkadot.io/#list/CENNZnet%20Azalea

## Building from Source

Make sure Rust is installed on your machine (see [here](Installing-Dependencies#Rust)).

Clone the repository and build the binary:

```console
$ git clone https://github.com/cennznet/cennznet --branch 1.0.0 && cd cennznet
$ cargo build --release # build
```

Then run the binary directly:
```console
$ ./target/release/cennznet \
    --chain=genesis/azalea.raw.json \
    --name=<NODE_NAME> \
    --telemetry-url=ws://telemetry.polkadot.io:1024
```

## To run a test blockchain locally
During development, you may want to interact with a local test net to test your program before connecting to the main blockchain. Interacting with the real blockchain results in in-reversible transactions, and almost all interactions will require some amount of payment, either as a form of transaction fees, or gas payment.

1. Build your cennznet locally, or setup the docker image of cennznet.
2. Launch the local chain using the following command:

```
./target/release/cennznet --chain=dev --base-path=/tmp/cennznet --name=test --validator --alice --unsafe-ws-external --ws-port=9944 --rpc-cors=all
```
``` --chain=dev``` means the local developer chain will be launched
``` --validator``` : Launch the chain with a local node as validator. The blockchain cannot produce new blocks if there are no validator connected.
``` --alice``` : use alice's account as the "origin" of the local node.
``` --unsafe-ws-external --ws-port=9944 --rpc-cors=all``` : Enables WebSocket so the node can be accessed using Cennznet's Web UI.

## Connecting to your Local test blockchain via UI
Once the local test chain is up and running, you can interact with it using the cennznet webpage UI. 
Go to the website: https://cennznet.io/#/settings
For the first option: ```remote node/endpoint to connect to``` select "Local Node" option instead of "CENNZnet", then select "Save and refresh".
You should be able to connect to the local chain now, and send transactions and queries via the website UI.


## Other Flags

To get detailed descriptions on the flags, run either of the following:
```console
$ docker run cennznet/cennznet:1.0.0 --help  # using docker
$ ./target/release/cennznet -- --help        # using binary
```
