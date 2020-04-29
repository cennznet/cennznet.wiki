>>Sylo Description and Overview here

Note: Sylo is based off https://en.wikipedia.org/wiki/Signal_Protocol

[Sylo whitepapers](https://www.sylo.io/whitepaper/)

## Accessing Sylo API with the UI

There are several runtime modules which expose the Sylo interfaces:
* syloE2Ee - exposes device registration along with the PreBundleKeyPairs required for signal protocol.
* syloGroups - an API for creating and managing user groups
* syloInbox - an API for sending and receiving binary data into a messaging system
* syloResponse - an API for managing the response to removing PreKeyBundles
* syloVault - a simple key-value pair storage for binary data, primarily used by syloGroups

[[/images/ui/extrinsics-sylo.png|sylo-extrinsic]]

Sylo storage can be accessed on [cennznet.io/#/chainstate](https://cennznet.io/#/chainstate), and select any of the `sylo` modules from the drop-down menu. 

## Accessing CENNZX Spot Exchange with the API

The javascript API provides the same interfaces available through the UI.

```node
/// Extrinsics
api.tx.cennzxSpot.buyAsset(recipient, assetToSell, assetToBuy, buyAmount, maximumSell);
api.tx.cennzxSpot.sellAsset(recipient, assetToSell, assetToBuy, sellAmount, minimumBuy);
api.tx.cennzxSpot.addLiquidity(assetId, minimumLiqudityToBuy, maximumAssetToPlace, coreAssetToPlace);
api.tx.cennzxSpot.removeLiquidity(assetId, liquidityToWithdraw, minimumAssetToWithdraw, minimumCoreAssetToWithdraw);

/// RPC Calls
api.rpc.cennzxSpot.buyPrice(assetToBuy, buyAmount, assetToSell);
api.rpc.cennzxSpot.sellAsset(assetToSell, sellAmount, assetToBuy);
api.rpc.cennzxSpot.liquidityValue(account, exchangeAsset);
api.rpc.cennzxSpot.liquidityPrice(exchangeAsset, liquidityAmount);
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


The CENNZX Spot is inspired by the [Uniswap protocol](https://uniswap.org/whitepaper.pdf).
