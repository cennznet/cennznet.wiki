In this guide, we explore examples of using CENNZnet's API.

Items covered in this guide include:
- Sending and Receiving Assets using the [Generic Assets](#generic-assets) module
- Trading and Investing on the [CENNZX Spot Exchange](#cennzx-spot-exchange)
- Paying for fees in your currency of choice using the [FeeExchange](#fee-exchange) option
- Setting and checking for claims using [Attestation]

Using smart contracts in the API is complex and will not be covered in this guide. However a good starting point is the [Smart Contracts on CENNZnet](Using-Smart-Contracts-on-Cennznet) page, and following the included links for more information when necessary.

## Generic Assets

### Transferring funds
The most common thing to do with Generic Assets is to transfer some funds.
The two core assets in CENNZnet are:
* CentraPay - id `16000`
* CENNZ - id `16001`

To transfer CentraPay:

```js
let centraPay = 16000;
let receiver = keyring.charlie.address;
let sender = keyring.Alice;
let amount = 123456;
let txHash = await api.tx.genericAsset.transfer(centraPay, receiver, amount)
    .signAndSend(sender);
```

As described in the [subscriptions documentation](subscriptions), getting a `txHash` does not mean the transaction has been included in a block. In addition, we probably want to know if the transaction was successful. To do this, we use a subscription:

```js
let waiting = true;
let success = false;

console.log(`Alice is transferring 1_500_000_000 to Bob`);

// Sign and send a transfer from Alice to Bob
const unsub = await api.tx.genericAsset
.transfer(assetId, keyring.bob.address, 1500000000)
.signAndSend(keyring.alice, ({ events = [], status }) => {
  console.log(`Current status is ${status.type}`);

  if (status.isFinalized) {
    console.log(`Transaction included at blockHash ${status.asFinalized}`);

    // Loop through Vec<EventRecord> to look for ExtrinsicSuccess
    events.forEach(({ phase, event }) => {
      console.log(`\t' ${phase}: ${event.section}.${event.method}:: ${event.data}`);
      if (event.section == 'system' && event.method == 'ExtrinsicSuccess') {
        success = true;
      }
    });
    unsub();
    waiting = false;
  }
});

// Wait until the extrinsic has been finalized
// (note: don't do this in production, sometimes tx are never finalized)
while(waiting) {
  await sleepMs(100);
}

if (success) {
  console.log("Transaction is Successful");
} else {
  console.log("Transaction Failed")
}
```

The above example uses a custom sleepMs function, which can be defined as follows:

```js
function sleepMs(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

The expected output shows the lifecycle of the transaction, and events emitted:

```
Alice is transferring 1500000000 to Bob
Current status is Ready
Current status is InBlock
Current status is Finalized
Transaction included at blockHash 0x1a91533ba80cf52c25e457495e8a9f2cf5ebcb842d527055d4c9003dce491fd3
        ' {"ApplyExtrinsic":2}: genericAsset.Transferred:: [16001,"5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY","5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty",1500000000]
        ' {"ApplyExtrinsic":2}: system.ExtrinsicSuccess:: [{"weight":10000,"class":"Normal","paysFee":true}]
Transaction is Successful
```


* Transferring funds
* Checking balances

## CENNZX Spot Exchange

* Putting liquidity into a pool
* Removing liqudity from a pool
* Trading
  * Buy
  * Sell
  * Paying Someone Else using a different Asset than the one you carry
* RPC calls to get prices etc
* RPC calls for liquidity

## Fee Exchange

Include:
* Sending transaction with an alternative asset

## Attestation

Include:
* Setting a claim
* Listening to claims being made using event subscription
* Listening for a specific claim using query subscription


