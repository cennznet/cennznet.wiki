A CENNZnet smart contract is some executable web assembly with an associated account on chain. It can use blockchain storage and interact with the CENNZnet runtime.

In general, any network user can invoke a smart contract provided they pay a fee (AKA gas) for the computational resources used e.g. CPU, storage, network, etc.

## When to Use a smart contract

Smart contracts allow developers to write applications which run on the blockchain. This is useful for business models which need additional services on top of what CENNZnet already provides.

## How to Write Smart Contracts

CENNZnet contracts are written in rust and cross-compiled to wasm. Parity (Substrate) provide a DSL (Domain Specific Language) to make this simpler, `Ink!`. The [ink! Smart Contracts docs](https://substrate.dev/docs/en/ecosystem/contracts/ink) give a great overview of the DSL.

There are several ways to get started with `Ink!`:
* Follow the [Substrate Contracts Workshop](https://substrate.dev/substrate-contracts-workshop/#/)
* Experiment with the [Ink! Playground Browser IDE](https://medium.com/stake-technologies/ink-playground-browser-ide-for-substrates-smart-contract-released-2b1555b085da)

## Deployment and Execution with CENNZnet UI

Navigate to [https://cennznet.io/#/contracts](cennznet.io/#/contracts)

[[images/ui/contract-empty.png]]

Click on the Code tab.

[[images/ui/contract-code.png]]

Click on Upload WASM, select


