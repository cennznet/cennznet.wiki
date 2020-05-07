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
- Trading in the [CENNZX Spot Exchange](#cennzx-spot-exchange)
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
The example app provides you with some example code on how to use some of the JS API to interact with CENNZnet. 
In this section, we will use some example use-cases to demonstrate how this app can be used.

#### Sending and receiving Assets
Use case: Alice want to send 2,000,000 units of asset ID:16000 to Bob. For this, you can use the "transfer" call.
1. Check the starting balances:

```
node index.js balances

Response:
>>>balances
Asset:16000: A: 1000000000000000000000000000, B:1000000000000000000000000000
```

2. Make the transfer transaction:

```
node index.js transfer bob 987654321 16000 true


Response:
>>>transfer
Current status is Ready
Current status is InBlock
Current status is Finalized
Transaction included at blockHash 0xadccc68ac731d5e1aea2c76a94103e48a5aac8464cdc8700804751d45190a826
	' {"ApplyExtrinsic":2}: genericAsset.Transferred:: [16000,"5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY","5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty",987654321]
	' {"ApplyExtrinsic":2}: system.ExtrinsicSuccess:: [{"weight":10000,"class":"Normal","paysFee":true}]
Transfer with sub to events. Amount:987654321, Asset:16000
Transaction is Successful
```

3. Check the new balances

```
node index.js balances

Response:                     
Asset:16000: A: 999999999999999999012345679, B:1000000000000000000987654321
```
As you can see, Alice has transferred some money into Bob's account.

#### Trading in the CENNZX spot exchange

#### Setting and checking for claims using the Attestation module
Use case: Alice wants to make some "Claim" about her opinion about Bob.
1. Create the claim
Alice claims that bob's "coolness" has a value of "average"
```
node index.js set_claim bob coolness average
```

2. Query the claim 

```
node index.js query_claim bob coolness

Response:
>>>query_claim
Claim about:bob on topic:coolness
Has value:average
```

3. Update the claim

```
node index.js set_claim bob coolness super-duper
```

4. Query the new value

```
node index.js query_claim bob coolness

Response:
>>>query_claim
Claim about:bob on topic:coolness
Has value:super-duper
```
The value has been updated.


5. Removing the claim

```
node index.js remove_claim bob coolness
```

6. Check if the claim is removed

```
node index.js query_claim bob coolness 

Response:
>>>query_claim
Claim about:bob on topic:coolness
Has value:
```
The value has been removed.


