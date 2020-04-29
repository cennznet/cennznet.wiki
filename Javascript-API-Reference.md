The CENNZnet blockchain features a rich API for developing your D'App.

The easiest way to get started is to follow our [API getting started guide](Interact-with-CENNZnet--using-the-API)

For a detailed reference on how the API works, see the [Polkadot API reference](https://polkadot.js.org/api/start/)

### API Object
The full Blockchain API is accessed by creating an API object:
```node
// Create the API and wait until ready
const api = await Api.create({
  provider: 'ws://localhost:9944'
});
```
The object needs:
* The websocket address (for testing locally, the default is `ws://localhost:9944`)

The import required to build the API object ios:
```node
const { Api } = require('@cennznet/api');
```

### Sending Extrinsics with Doughnut

One of the key features of CENNZnet is delegated dispatch calls. This allows `Bob` to give `Alice` permissions using `Bob's` account.

When sending an extrinsic, doughnuts are attached when signing:

```node
const txHash = await api.tx.genericAsset
  .transfer(assetId, keyring.charlie.address, 1_500_000_000)
  .signAndSend(keyring.alice, {doughnut: encoded_doughnut});
```