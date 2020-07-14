The CENNZX Spot enables seamless fee payment experience on CENNZnet and makes token exchange instant and easy. The CENNZX Spot eliminates rent extraction and centralised services, while prioritising decentralisation, usability and security.

## Overview

### CENNZX Spot vs Order Book Exchange
Unlike the order book trading exchange model, where there are buy orders and sell orders and the exchange matches up both sides for a trade, CENNZX Spot uses on-chain reserve with automatic pricing and allows users to trade directly against its protocol, rather than other traders or market makers.

As market maker (or liquidity provider) on an order book exchange, you maintain a spread between two assets and slowly accumulate profits, but this usually requires you to have a large amount of initial capital. Whereas on CENNZX Spot, it pulls liquidity from a number of providers, automates pricing and spread and fees are split proportional to their contribution - hence a much more user-friendly and decentralised experience. The protocol does not collect any platform fees. All fees are put back to the pool and collected when a liquidity provider exits from the pool.

### Price Determination / Exchange Rate
CENNZX Spot uses a constant product market maker where investors lock up some amount of two assets, forming the assets' "Reserve Pool" for that exchange. In CENNZnet the two assets are always CentraPay and one other asset.

The exchange rate is based on the ratio between the size of the two asset's Reserve Pool. For example, given a reserve pool of Asset A and CentraPay with 10,000 Asset A and 1,000 CentraPay, then the exchange rate will roughly be:

10(Asset A):1(CentraPay).

The protocol will attempt to keep the product of two assets in the Reserve Pool constant. As the Reserve Pool of one of the two assets shrinks in size, that asset will become more valuable, and vice versa.

## Using the Exchange

### As a trader
A user can trade via `buyAsset` and `sellAsset` extrinsics, provided the CentraPay-Asset pools exist for both the specified `asset_to_buy` and `asset_to_sell`. The cost to buy and sell assets can be checked at any time using the RPC calls `cennzx_buyPrice` and `cennzx_sellPrice`.

#### Trading Fee
A fee of 0.3% is charged for trading between a CentraPay-Asset pair or vice-a-versa. For a Cennz->CentraPay trade, 0.3% fee in Cennz is paid. For CentraPay->Cennz trade, 0.3% fee in CentraPay is paid. All fees are put back to the pool. Based on the liquidity provider's contribution to the pool, the fees are distributed among them.

_Note: When neither asset in a trade are CentraPay, the trade is made by executing two exchanges: one between the user and the exchange, and one between the two exchange pools - this results in paying fees to each exchange pool._

### As a Liquidity Provider
If an asset does not yet have an exchange, it can be created and liquidity added via `addLiquidity`. Liquidity providers are required to deposit an equivalent value of both CentraPay and the relevant asset into the exchange pool.

Alternatively, if an asset does have an exchange, a user can add liquidity via `addLiquidity`, but must provide liquidity in CentraPay and the relevant asset at the ratio currently in the liquidity pool. The cost to add a certain volume of liquidity can be checked at any time using the RPC call `cennzx_liquidityPrice`.

At any time a liquidity provider may withdraw their liquidity via `removeLiquidity`. The liquidity provider will receive CentraPay and the relevant asset as a proportion of the total pool holdings equivalent to the proportion of liquidity withdrawn versus the total pool liquidity. The holdings of a liquidity provider can be checked at any time using the RPC call `cennzx_liquidityValue`.

## Accessing CENNZX Spot Exchange with the UI

To trade or provide liquidity on the exchange, go to [cennznet.io][cennznet_io_extrinsics], and select `cennzxSpot` from the drop-down menu. There will be options to:
* `buyAsset` - buy a specific amount of a nominated `buy_asset` in exchange for a maximum amount of `sell_asset`
* `sellAsset` - sell a specific amount of a nominated `sell_asset` in exchange for at least a minimum amount of `buy_asset`
* `addLiquidity` - become a liquidity provider
* `removeLiquidity` - recover your holdings as a liquidity provider

[[/images/ui/extrinsics-cennzx.png|cennzx-extrinsic]]

To access pricing data, go to [cennznet.io][cennznet_io_toolbox], and select `cennzxSpot` from the drop-down menu. There will be options to query:
* `buyPrice` - how much `sell_asset` is required to obtain a specific amount of `buy_asset`
* `sellPrice` - how much `buy_asset` would be obtained for a specific amount of `sell_asset`
* `liquidityPrice` - how much liquidity would cost in terms of a specific asset and CentraPay on that asset's exchange
* `liquidityValue` - the value of an account's liquidity holding for a specific asset exchange
![](https://i.imgur.com/w9cZymt.png)

LiquidityValue - A user can check the value of any account's liquidity using an RPC call **liquidityValue** by specifying accountId and assetId. Lets say when initial liquidity of 10,000 is added by ALICE for asset XYZ, then this RPC call will return **[liquidity volume, core value, asset value]** - [10000, 10000, 10000]

LiquidityPrice - A user can check the price of an exchanges liquidity using an RPC call **liquidityPrice** by specifying assetId and liquidity to buy. This can beneficial for investor to know what combination of CORE-TRADE asset is required to invest in the liqudity pool. If initially pool of asset XYZ with core asset CPAY has 10,000 XYZ and 10,000 CPAY invested. The next investor can call this function to know for investing x amount of core asset, what would be trade asset required.. so lets say for 5000 CPAY, liquidityPrice will return **[core amount, trade asset amount]** - [5000, 5001]

## Accessing CENNZX Spot Exchange with the API

The javascript API provides the same interfaces available through the UI.

```js
/// Extrinsics
api.tx.cennzxSpot.buyAsset(recipient, assetToSell, assetToBuy, buyAmount, maximumSell);
api.tx.cennzxSpot.sellAsset(recipient, assetToSell, assetToBuy, sellAmount, minimumBuy);
api.tx.cennzxSpot.addLiquidity(assetId, minimumLiqudityToBuy, maximumAssetToPlace, coreAssetToPlace);
api.tx.cennzxSpot.removeLiquidity(assetId, liquidityToWithdraw, minimumAssetToWithdraw, minimumCoreAssetToWithdraw);

/// RPC Calls
api.rpc.cennzx.buyPrice(assetToBuy, buyAmount, assetToSell);
api.rpc.cennzx.sellPrice(assetToSell, sellAmount, assetToBuy);
api.rpc.cennzx.liquidityValue(account, exchangeAsset);
api.rpc.cennzx.liquidityPrice(exchangeAsset, liquidityAmount);
```

_Note: if the calling account should always receive the traded token, we can set recipient to `null`:_

```node
api.tx.cennzxSpot.buyAsset(null, assetToSell, assetToBuy, buyAmount, maximumSell);
```

To pay transaction fees in a nominated asset through the CENNZX Spot exchange, we can use a "transaction payment" object:
```node
import {generateTransactionPayment} from '@cennznet/types/runtime/transaction-payment/TransactionPayment';
// ...
const transactionPayment = generateTransactionPayment({tip:0, assetId:CENNZ, maxPayment});
const unsub = await api.tx.genericAsset.transfer(CENNZ, bob.address, 10000)
  .signAndSend(alice,  {transactionPayment}, (result) => {
// ...etc
```

## Applications

### Paying a Merchant in a Different Asset

A common use case is when users need to pay merchants in an asset they don't hold. With CENNZX Spot you can pay a merchant in one atomic transaction by specifying the merchant as the recipient in `buyAsset`.

### Seamless Fee Payment

Transaction fees can be paid in any asset, provided there's liquidity in the CENNZX Spot. This is achieved by attaching a `FeeExchange` to an extrinsic which will then seamlessly convert the elected asset into CentraPay for fees. This streamlines user onboarding and in-app experience. This feature is also available for paying gas on CENNZnet smart contracts.

In the "transaction payment" example provided in the section above, the ```transactionPayment``` object created contains ways to pay for the transaction fee for the ```transfer``` extrinsics call. ```assetId:CENNZ``` can be replaced with any asset ID, and the CENNZ X Exchange will automatically convert it into the correct asset for fee payment.

***

The CENNZX Spot is inspired by the [Uniswap protocol][uniswap]

[cennznet_io_extrinsics]: https://cennznet.io/#/extrinsics
[cennznet_io_toolbox]: https://cennznet.io/#/toolbox
[uniswap]: https://uniswap.org/whitepaper.pdf
