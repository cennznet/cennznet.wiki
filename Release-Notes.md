## CENNZnet v1.1.0-rc1 
* Integrates Plug v1.0.0-rc4
   - Transaction pool fixes
   - Split tx pool and offchain notification handling
     Instead of having the tx pool and the off-chain worker being feed from the same import notification stream, this pr splits them to use two different streams. The first advantage of this split is that the tx pool will not be spawned anymore in another task and instead will directly process the notification in the same task. This has the advantage of being faster when the system is being under load, as the tx pool will not be waiting for being scheduled to handle the notification.
   - Add generic asset RPC call for querying asset metadata
   - Add deposit/withdraw events to EVM module

* Bump stable rust version in build to 1.44.1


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
