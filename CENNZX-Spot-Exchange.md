[[https://portal.centrality.ai/wp-content/uploads/2019/03/icon1-3.png]]

The CENNZX Spot enables seamless fee payment experience on CENNZnet and makes token exchange instant and easy. The CENNZX Spot eliminates rent extraction and centralised services, while prioritising decentralisation, usability and security.

## Overview

### CENNZX Spot vs Order Book Exchange
Unlike the order book trading exchange model, where there are buy orders and sell orders and the exchange matches up both sides for a trade, CENNZX Spot uses on-chain reserve with automatic pricing and allows users to trade directly against its protocol, rather than other traders or market makers.

As market maker (or liquidity provider) on an order book exchange, you maintain a spread between two assets and slowly accumulate profits, but this usually requires you to have a large amount of initial capital. Whereas on CENNZX Spot, it pulls liquidity from a number of providers, automates pricing and spread and fees are split proportional to their contribution - hence a much more user-friendly and decentralised experience. The protocol does not collect any platform fees. All fees are put back to the pool and collected when a liquidity provider exits from the pool.

### Price Determination
For price determination, it uses a constant product market maker, where you lock up reserves of two assets - in CENNZnet it's always CentraPay and one other asset. The protocol keeps the product of two assets constant. For example, if a liquidity provider locks up an initial 1000 CentraPay and 10 CENNZ, then the product `1000 x 10 = 10,000` never drops (technically the constant grows slightly as fees get put back to the pool after each trade). This means the price is based off the ratio of the two assets and is set by arbitrageurs.

## Using the Exchange

### As a trader
A user can trade via `buyAsset` and `sellAsset` extrinsics, provided the CentraPay-Asset pools exist for both the specified `asset_to_buy` and `asset_to_sell`. The cost to buy and sell assets can be checked at any time using the RPC calls `cennzx_buyPrice` and `cennzx_sellPrice`.

#### Trading Fee
A fee of 0.3% is charged for trading between a CentraPay-Asset pair or vice-a-versa. For a Cennz->CentraPay trade, 0.3% fee in Cennz is paid. For CentraPay->Cennz trade, 0.3% fee in CentraPay is paid. All fees are put back to the pool. Based on the liquidity provider's contribution to the pool, the fees are distributed among them.

_Note: When neither asset in a trade are CentraPay, the trade is made by executing two exchanges: one between the user and the exchange, and one between the two exchange pools - this will results in paying fees twice, once to each exchange pool._

### As a Liquidity Provider
If an asset does not yet have an exchange, it can be created and liquidity added via `addLiquidity`. Liquidity providers are required to deposit an equivalent value of both CentraPay and the relevant asset into the exchange pool.

Alternatively, if an asset does have an exchange, a user can add liquidity via `addLiquidity`, but must provide liquidity in CentraPay and the relevant asset at the ratio currently in the liquidity pool. The cost to add a certain volume of liquidity can be checked at any time using the RPC call `cennzx_liquidityPrice`.

At any time a liquidity provider may withdraw their liquidity via `withdrawLiquidity`. The liquidity provider will receive CentraPay and the relevant asset as a proportion of the total pool holdings equivalent to the proportion of liquidity withdrawn versus the total pool liquidity. The holdings of a liquidity provider can be checked at any time using the RPC call `cennzx_liquidityValue`.

## Applications

### Paying a Merchant in a Different Asset
Apart from exchanging between assets, another common use case is when users need to pay others e.g. merchants in an asset they don't have. With CENNZX Spot you can achieve both in one atomic transaction by specifying recipient address and assets to exchange (via assetToAssetTransfer, assetToCoreTransfer and coreToAssetTransfer).

### Seamless Fee Payment
Transaction fees can be paid in any asset, provided there's liquidity in the CENNZX Spot. This is achieved by attaching a `FeeExchange` to an extrinsic which will then seamlessly convert the elected asset into CentraPay for fees. This streamlines user onboarding and in-app experience.


***


The CENNZX Spot is inspired by the [Uniswap protocol](https://uniswap.org/whitepaper.pdf).