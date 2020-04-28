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
$ ./init.sh             # install required toolchains
$ cargo build --release # build
```

Then run the binary directly:
```console
$ ./target/release/cennznet \
    --chain=genesis/azalea.raw.json \
    --name=<NODE_NAME> \
    --telemetry-url=ws://telemetry.polkadot.io:1024
```

## Other Flags

To get detailed descriptions on the flags, run either of the following:
```console
$ docker run cennznet/cennznet:1.0.0 --help  # using docker
$ ./target/release/cennznet -- --help        # using binary
```
