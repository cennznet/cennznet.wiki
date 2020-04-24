Run a CENNZnet full node with docker

```bash
docker run cennznet/cennznet:1.0.0 \
    --chain=azalea \
    --name=<NODE_NAME> \
    --telemetry-url=ws://telemetry.polkadot.io:1024
```

Check its status on telemetry:
https://telemetry.polkadot.io/#list/CENNZnet%20Azalea

Without docker, clone and build the binary
```bash
# Build
git clone https://github.com/cennznet/cennznet --branch 1.0.0 --single-branch
cd cennznet && ./init.sh && cargo build --release

# Run (must use genesis JSON file)
./target/release/cennznet
    --chain=genesis/azalea.raw.json \
    --name=<NODE_NAME> \
    --telemetry-url=ws://telemetry.polkadot.io:1024
```
