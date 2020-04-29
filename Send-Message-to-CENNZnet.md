How to send send transaction to CENNZnet

Use Generic Asset for example

Start you local dev node with CENNZnet:

```sh
docker run cennznet/cennznet:1.0.0 --chain=dev --name=alice --base-path=/tmp/alice --validator --alice --unsafe-ws-external --ws-port=9944 --rpc-cors=all
```

## 


## Send extrinsics with UI

Refer to `How to use CENNZ-UI` documentation

## Send extrinsics with API

We are using the `keyring.alice` and `keyring.bob` test accounts which are immediately available on a develop blockchain. 


```node
// Get the testing pairs
const keyring = testingPairs.default({ type: 'sr25519'});

console.log(`Alice is transferring 1_500_000_000 to Bob`);

// Sign and send a transfer from Alice to Bob
const txHash = await api.tx.genericAsset
  .transfer(keyring.bob.address, "1_500_000_000", '10006')
  .signAndSend(keyring.alice);

// Show the hash
console.log(`Transaction submitted with hash ${txHash}`);
```

If you run it, you will see the following on the console:

```
Transaction submitted with hash <Some Hash>
```

That means that a transaction has been submitted to the blockchain and state data will be updated when it is processed.

## Send message to the contract
Refer to [call the contract](https://substrate.dev/substrate-contracts-workshop/#/0/calling-your-contract) in Substrate 