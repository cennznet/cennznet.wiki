The examples used here will focus on CENNZ and CentraPay assets, thier asset IDs are:
* CentraPay - id `16000`
* CENNZ - id `16001`


## Trading

Trading on CENNZXSpot allow you to either `buy` or `sell` a specific `amount` of asset at a market rate.

### Buying
When you want to buy a specific `amount` of an asset, there are two useful calls to take advantage of.

To find out the current `buy` price of an asset use the RPC api. For example, if we wanted to buy `5000 CentraPay` using `CENNZ`
```js
let centraPay = 16000;
let cennz = 16001;
let amount = 5000;

let price = await api.rpc.cennzxSpot.buyPrice(centraPay, 5000, cennz);

console.log(`${amount} CentraPay can be bought for ${price} CENNZ`);
```

Assuming there is some liquidity in the CENNZ/CentraPay pool, we should

### Selling


### Transferring an asset that you don't own to another account
The CENNZX Spot exchange allows us to pay someone else in an asset we don't own.

For example, say that Alice has no `CentraPay`, but Dave requires `1000 CentraPay` for his services. Alice can use CENNZX Spot to pay Dave using Alice's `CENNZ` balance:

```js
let centraPay = 16000;
let cennz = 16001;
let amount = 1000;
let max_cennz_to_sell = 1500;
let recepient = keyring.dave.address;

let txHash = await api.tx.cennzxSpot
  .buyAsset(recepient, cennz, centraPay, amount, max_cennz_to_sell)
  .signAndSend(keyring.alice);
```

Usually, for trade critical transactions, you will want to ensure that the trade actually completes successfully as well. See the [Generic Assets API Examples](API-examples-Generic-Assets) for how to subscribe to an extrinsics outcome.


## Investing





* Putting liquidity into a pool
* Removing liqudity from a pool
* Trading
  * Buy
  * Sell
  * Paying Someone Else using a different Asset than the one you carry
* RPC calls to get prices etc
* RPC calls for liquidity