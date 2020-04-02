Run a CENNZnet full node with docker

```bash
docker run cennznet/cennznet:1.0.0 \
--chain=azalea \
--name=<node-name> \
 --telemetry-url=ws://telemetry.polkadot.io:1024
```

Check it's status on telemetry
https://telemetry.polkadot.io/#list/CENNZnet%20Azalea