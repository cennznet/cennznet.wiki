## CENNZnet v1.1.0-rc1 
* Integrates Plug v1.0.0-rc4
   - Stabilizes the transaction pool
   - Splits the notification stream for the transaction pool and the off-chain worker. It makes the whole system faster under load.
   - Adds a Generic Asset RPC call for querying asset metadata
   - Fixes a few Generic Asset issues and refactors it for maintainability
   - Enables gas fee payment in Contracts to be implemented with different strategies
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
* Bump stable rust version in build to 1.44.1
* Scales down CPAY and CENNZ balances and fee payments for a better user experience
 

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
