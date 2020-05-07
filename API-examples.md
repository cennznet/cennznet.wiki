Module specific examples:
* [Generic Asset Module](https://github.com/cennznet/cennznet/wiki/API-examples-Generic-Assets)
* [CENNZX Spot exchange](https://github.com/cennznet/cennznet/wiki/API-examples-CENNZX-Spot)
* [Attestation Module](https://github.com/cennznet/cennznet/wiki/API-examples-Attestation)

Using smart contracts in the API is complex and will not be covered in this guide. However a good starting point is the [Smart Contracts on CENNZnet](Using-Smart-Contracts-on-Cennznet) page, and following the included links for more information when necessary.

## Example JS App

We have created an example JS app with a basic CLI that provides you with examples of using CENNZnet's API.
You can find the [code repository here](https://github.com/cennznet/api-example-app).

Before you start here, please look through the [Cennznet JS API page](https://github.com/cennznet/cennznet/wiki/Interact-with-CENNZnet--using-the-API)

You will need to Install Node.js (>=10.16.3) and Yarn (>= 1.19.0).

Items covered in this guide include:
- How to launch the JS example app.
- How to use the example app and find more information.
- Example use-case of exploring the CENNZnet's API using the example app.

We will cover 3 example use-cases:
- Sending and Receiving Assets using the [Generic Assets](API-examples-Generic-Assets) module
- Trading and Investing in the [CENNZX Spot Exchange](#cennzx-spot-exchange)
- Setting and checking for claims using [Attestation]

### How to get started with the JS app
1. Clone the example app [code repository](https://github.com/cennznet/api-example-app)

```
git clone https://github.com/cennznet/api-example-app.git
```

2. Navigate to your project folder 

```
cd api-example-app
yarn install
cd src
```

Now you are all set up. For the app to work, you need to run a local test chain to interact with.
Follow the instruction here [to setup a local dev chain](https://github.com/cennznet/cennznet/wiki/Running-a-Full-Node#to-run-a-test-blockchain-locally).

You can run the example app now.

```
node index.js --help
```

You should see a list of supported commands and how to use them.

### How to use the JS app
You can call the functions provided in this app to interact with your blockchain. To call a function, append the name of the function and parameters as arguments.

```
node index.js balances
```
You should see some results returned from querying the chain on current balances for A(lice) and B(ob).

For each of the supported commands, some parameters may be options. You can get more info on it by:

```
node index.js transfer -h
```
You should now see more info about how to use this command.

```
Enter the command you want to call as arguments.
Supported Commands:
Generic Asset:
transfer <to> <amount> <asset_id> <sub>: Alice will transfer some money to <to>
balances <asset_id>: Check current balances for Alice and Bob
```

Arguments with [] mean they are optional. If they are not entered, a default value will be used.
i.e.[asset_id] will be defaulted to 16000.

If you want to find out more about how the JS API is being called, you can find the source code inside their dedicated modules. For example, the "transfer" command can be found inside the "generic_asset.js" file.


### Example use-cases
#### Sending and receiving Assets
 


#### Trading and investing in the CENNZX spot exchange

#### Setting and checking for claims using the Attestation module



