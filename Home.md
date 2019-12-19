# Useful Links
* [Docker Images](https://hub.docker.com/r/cennznet/cennznet/tags)

# Release Notes

## Cennznet V1.0.0-rc1

`docker pull cennznet/cennznet:1.0.0-rc1`

* Integrates Plug V1.0.0
* Replaces AURA consensus with BABE consensus
* Replaces fees module with transaction-payment

# Repository Relationships

Repo relationships:
- `cennznet/cennznet` depends on `cennznet/plug-blockchain`
- `cennznet/plug-blockchain` is fork of `paritytech/substrate`
- `cennznet/substrate` is also a fork of `paritytech/substrate` but its purpose is submit PRs to upstream. No project in `cennznet` depends on it directly.