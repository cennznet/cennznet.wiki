The examples used here will focus on CENNZ and CentraPay assets, thier asset IDs are:
* CentraPay - id `16000`
* CENNZ - id `16001`


## Trading

Trading on CENNZXSpot allow you to either `buy` or `sell` a specific `amount` of asset at a market rate.

### Buying
When you want to buy a specific `amount` of an asset, there are two useful calls:
* `buyPrice`
* `buyAsset`

To find out the current `buy` price of an asset use the RPC API. For example, if we wanted to buy `5000 CentraPay` using `CENNZ`
```js
let centraPay = 16000;
let cennz = 16001;
let amount = 5000;

let price = await api.rpc.cennzx.buyPrice(centraPay, amount, cennz);

console.log(`${amount} CentraPay can be bought for ${price} CENNZ`);
```
Assuming there is some liquidity in the CENNZ/CentraPay pool, we should see something like this:
```
5000 CentraPay can be bought for 5016 CENNZ
```
Unfortunately, `api.rpc.cennzx` calls cannot be subscribed to directly, but we could achieve this by subscribing to `cennzxSpot` related events - or even storage changes on the exchangePool's balance (advanced).

If we decide that the price of CentraPay is fair we can execute a trade:
```js
let maxCennzToSell = 5016;

let txHash = await api.tx.cennzxSpot
  .buyAsset(null, cennz, centraPay, amount, maxCennzToSell)
  .signAndSend(keyring.alice);
```
The `null` argument specifies that the `recipient` of the trade is the `trader`; see below for an example where we specify another account to receive the traded asset.

### Selling
When you want to sell a specific `amount` of an asset, there are two useful calls:
* `sellPrice`
* `sellAsset`

To find out the current `sell` price of an asset use the RPC API. For example, if we wanted to sell `5000 CENNZ` for `CentraPay`
```js
let centraPay = 16000;
let cennz = 16001;
let amount = 5000;

let price = await api.rpc.cennzx.sellPrice(cennz, amount, centraPay);

console.log(`${amount} CENNZ can be sold for ${price} CentraPay`);
```
Assuming there is some liquidity in the CENNZ/CentraPay pool, we should see something like this:
```
5000 CENNZ can be sold for 4985 CentraPay
```

If we decide that the amount of CentraPay is fair we can execute a trade:
```js
let minCentraPayToBuy = 4985;

let txHash = await api.tx.cennzxSpot
  .buyAsset(null, cennz, centraPay, amount, minCentraPayToBuy)
  .signAndSend(keyring.alice);
```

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

Usually, for trade-critical transactions, you will want to ensure that the trade completes successfully as well. See the [Generic Assets API Examples](API-examples-Generic-Assets) for how to subscribe to an extrinsics outcome.


## Investing





* Putting liquidity into a pool
* Removing liqudity from a pool
* Trading
  * Buy
  * Sell
  * Paying Someone Else using a different Asset than the one you carry
* RPC calls to get prices etc
* RPC calls for liquidity