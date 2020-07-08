## CENNZnet v1.1.0-rc1 
* Integrates Plug v1.0.0-rc4:
   - Stabilizes the transaction pool
   - Splits the notification stream for the transaction pool and the off-chain worker. It makes the whole system faster under load.
   - Adds a Generic Asset RPC call for querying asset metadata
   - Fixes a few Generic Asset issues and refactors it for maintainability
   - Adds Dispatch Method Arguments
   - Adds deposit/withdraw events to EVM module
   - Makes EVM gasometer configurable
   - Allows syncing to peers with finalized common blocks 
   - Fixes propagation in the network
   - Passes transaction source to validate_transaction
   - Splits PrimaryPreDigest and SecondaryPreDigest
   - Makes Treasury tip `KeepAlive`
   - Allows Grandpa noting same sets in gossips with different authorities
   - Adds support for hard forking any pending standard changes to Grandpa
   - Fixes a couple of network syncing issues
   - Bumps doughnut-rs version
* Add support for multi-currency payment of the fees including the gas fee
* Scales down CPAY and CENNZ balances plus fee payments for a better user experience
* Improves on the staking reward curve
* Fixes authorship reward payment
* Unravels imbalance calculation in the Transaction Payment module
* Implements CENNZnut Contract Validation
* Adds CENNZxSpot Liquidity Check RPCs
* Refactors CENNZxSpot for clarity and improves on doc comments
* Refactors the Sylo module for maintainability
* Bump stable rust version to 1.44.1

## CENNZnet v1.0.0-rc3.1 (Stability) 🔨
* Integrates Plug v1.0.0-rc3: 
   - Enables gas fee payment in Contracts to be implemented with different strategies
   - Improves Attestation module
   - Updates doughnut-rs version for codec and schnorrkel compatibility
   - Introduces Prometheus metric endpoint and makes many different modules report their metrics
   - Make Utility/Recovery passthrough always pay a fee
   - Adds fork-awareness and finalization notifications to transaction pool watchers
   - Allows Contracts to distinguish out of gas from other traps
   - Opens one substream for each notifications protocol (finality-grandpa)
   - Waits for RPC server to clean up on shutdown
   - Validates block responses for Sync required data
   - Forgets peer-set manager nodes after 5mn
   - Adds the subscribe_all_heads RPC
   - Fixes the notification sinks leak during initial sync of the client
* Adds support for multi-currency gas and fee payments
* Awards transaction fees equally to all validators
* Adds the CENNZxSpot price query RPC
* Use standard types and checked methods for large integer calculations in CENNZxSpot
* Improves the staking module code around invulnerable validators.
* Amortises validator reward payouts

## CENNZnet v1.0.0-rc1 (Stability) 🔨
* Integrates Plug v1.0.0-rc1
  - Runtime doughnut permissioning
  - Block finalization fixes
  - Extensible transactions improve transaction life cycle hooks and provide great flexibility for extension going forward
* New contract RPC endpoint like `ethCall` for dummy executions + gas cost estimates
* Replaces AURA consensus with BABE consensus
* Replaces `fees` module with `transaction-payment`
  - Enables setting tx priority via `tip`
* Consolidation and cleanups to arithmetic types

Docker image 🐳
`docker pull cennznet/cennznet:1.0.0-rc1`