# Useful Links
* [Docker Images](https://hub.docker.com/r/cennznet/cennznet/tags)

# Release Notes

## CENNZnet v1.0.0-rc1 (Stability) 🔨

* Integrates Plug v1.0.0-rc1
  - Runtime doughnut permissioning
  - Block finalization fixes
  - Extensible transactions improves transaction life cycle hooks and provides great flexibility for extension going forward
* New contract RPC endpoint like `ethCall` for dummy executions + gas cost estimates
* Replaces AURA consensus with BABE consensus
* Replaces `fees` module with `transaction-payment`
  - Enables setting tx priority via `tip`
* Consolidation and clean ups to arithmetic types

Docker image 🐳
`docker pull cennznet/cennznet:1.0.0-rc1`

# Repository Relationships

- `cennznet/cennznet` depends on `plugblockchain/plug-blockchain` (historically `cennznet/plug-blockchain`)
- `cennznet/substrate` is also a fork of `paritytech/substrate` but its purpose is submit PRs to upstream. No project in `cennznet` depends on it directly.