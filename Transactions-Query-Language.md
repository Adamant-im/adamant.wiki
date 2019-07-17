To expand opportunities of interaction with transactions you may use available parametres (separately or all together at once) below.


## Filter by one parameter

If you need get list of transactions from list of transactions filtered by only one parameter you can send *GET* request to endpoint *api/transactions* or *api/blocks* with determining *?* and parameter at end. The parameter must have valid form and should not be empty.


### Syntax:

```
GET http:/[node address]/[endpoint]?parameter={parameter value}

```

### Example
```
http://endless.adamant.im/api/transactions?fromHeight=10336065
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 59010663,
    "transactions": [{
        "id": "11412430180785882609",
        "height": 10336066,
        "blockId": "14278911529166118529",
        "type": 8,
        "timestamp": 59009692,
        "senderPublicKey": "aa8c981b599ac3a25500090cfac0422bc7577188d55d2dc6ca46705ca7e16601",
        "senderId": "U16909039249616710117",
        "recipientId": "U4849441878609670165",
        "recipientPublicKey": "300e2ccd4bff6304cd5bc94824c0f0d8e8693592f8deaa2b2b599ebb15f0232a",
        "amount": 0,
        "fee": 100000,
        "signature": "091e0b1cd2693ff7a87b4b80a4328a8ba16ad628705c4f652cec5ef0ec167c51e0c78bc4a4a8d2163c4972f201fccc971c87e7231e7f3bb895fd974cf135b000",
        "signatures": [],
        "confirmations": 193,
        "asset": {}
    }, {
        "id": "3410236652915779193",
        "height": 10336084,
        "blockId": "13281718967217294073",
        "type": 8,
        "timestamp": 59009780,
        "senderPublicKey": "300e2ccd4bff6304cd5bc94824c0f0d8e8693592f8deaa2b2b599ebb15f0232a",
        "senderId": "U4849441878609670165",
        "recipientId": "U16909039249616710117",
        "recipientPublicKey": "aa8c981b599ac3a25500090cfac0422bc7577188d55d2dc6ca46705ca7e16601",
        "amount": 0,
        "fee": 100000,
        "signature": "95a2af76e6c9b2c53c374d4c7f8a34e91ad25088a2e2c28b2ebad68cd4a54de4b92c25cd1e5db44879210249ee4f6724bd107befe5e969a08b5ca38b4f0e1105",
        "signatures": [],
        "confirmations": 175,
        "asset": {}
    }],
    "count": "2"
}
```

## Filter by several parameters

If you need to get list of transactions filtered by any parameter from several you can use such case: send *GET* request to endpoint *api/transactions* or *api/blocks* with determining *?* and parameters joind by *&*. Parameters should not be empty  must have valid form. 


### Syntax:

```
GET http:/[node address]/[endpoint]?parameter1={parameter1 value}&parameter2={parameter2 value}&parameter3={parameter3 value}...

```

### Example
```
http://endless.adamant.im/api/transactions?fromHeight=10336065&blockId=7917597195203393333
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 59011159,
    "transactions": [{
        "id": "3410236652915779193",
        "height": 10336084,
        "blockId": "13281718967217294073",
        "type": 8,
        "timestamp": 59009780,
        "senderPublicKey": "300e2ccd4bff6304cd5bc94824c0f0d8e8693592f8deaa2b2b599ebb15f0232a",
        "senderId": "U4849441878609670165",
        "recipientId": "U16909039249616710117",
        "recipientPublicKey": "aa8c981b599ac3a25500090cfac0422bc7577188d55d2dc6ca46705ca7e16601",
        "amount": 0,
        "fee": 100000,
        "signature": "95a2af76e6c9b2c53c374d4c7f8a34e91ad25088a2e2c28b2ebad68cd4a54de4b92c25cd1e5db44879210249ee4f6724bd107befe5e969a08b5ca38b4f0e1105",
        "signatures": [],
        "confirmations": 273,
        "asset": {}
    }, {
        "id": "12810335978558620573",
        "height": 6091604,
        "blockId": "7917597195203393333",
        "type": 0,
        "timestamp": 37656340,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U18322695495053155871",
        "recipientPublicKey": "51a0ade2c0184d0049130c06911bbf30dc79de715ba29b7496ab443cf49ea5d7",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "1f615528f133cfaeb865b50954b5dcaaaf66d6a2746c0945d506dedb4e9b7de01317c205f832002efe5b50a7e6d5503c5b83b0eb5279caa90aea4c0cd499a00f",
        "signatures": [],
        "confirmations": 4244753,
        "asset": {}
    }, {
        "id": "11412430180785882609",
        "height": 10336066,
        "blockId": "14278911529166118529",
        "type": 8,
        "timestamp": 59009692,
        "senderPublicKey": "aa8c981b599ac3a25500090cfac0422bc7577188d55d2dc6ca46705ca7e16601",
        "senderId": "U16909039249616710117",
        "recipientId": "U4849441878609670165",
        "recipientPublicKey": "300e2ccd4bff6304cd5bc94824c0f0d8e8693592f8deaa2b2b599ebb15f0232a",
        "amount": 0,
        "fee": 100000,
        "signature": "091e0b1cd2693ff7a87b4b80a4328a8ba16ad628705c4f652cec5ef0ec167c51e0c78bc4a4a8d2163c4972f201fccc971c87e7231e7f3bb895fd974cf135b000",
        "signatures": [],
        "confirmations": 291,
        "asset": {}
    }],
    "count": "3"
}
```

## Filter by several parameters at the same time

If you need to get list of transactions filtered by all parameters from several at simultaneously you may use [send previous request case](#Filter-by-several-parameters) but instead *&* point *&and:* constraction to join parameters. Parameters should not be empty  must have valid form. 


### Syntax:

```
GET http:/[node address]/[api/transactions]?parameter1={parameter1 value}&and:parameter2={parameter2 value}&and:parameter3={parameter3 value}...

```

### Example
```
http://endless.adamant.im/api/transactions?fromHeight=1336065&and:blockId=7917597195203393333
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 59011592,
    "transactions": [{
        "id": "12810335978558620573",
        "height": 6091604,
        "blockId": "7917597195203393333",
        "type": 0,
        "timestamp": 37656340,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U18322695495053155871",
        "recipientPublicKey": "51a0ade2c0184d0049130c06911bbf30dc79de715ba29b7496ab443cf49ea5d7",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "1f615528f133cfaeb865b50954b5dcaaaf66d6a2746c0945d506dedb4e9b7de01317c205f832002efe5b50a7e6d5503c5b83b0eb5279caa90aea4c0cd499a00f",
        "signatures": [],
        "confirmations": 4244841,
        "asset": {}
    }],
    "count": "1"
}

```

## Available parameters for Transaction Filter

* **blockId**

**Purpose:** show all transactions in block

**Format:** String

***Example***
```
http://endless.adamant.im/api/transactions?blockId=7917597195203393333
```

***Answer example***
```
{
    "success": true,
    "nodeTimestamp": 59011592,
    "transactions": [{
        "id": "12810335978558620573",
        "height": 6091604,
        "blockId": "7917597195203393333",
        "type": 0,
        "timestamp": 37656340,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U18322695495053155871",
        "recipientPublicKey": "51a0ade2c0184d0049130c06911bbf30dc79de715ba29b7496ab443cf49ea5d7",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "1f615528f133cfaeb865b50954b5dcaaaf66d6a2746c0945d506dedb4e9b7de01317c205f832002efe5b50a7e6d5503c5b83b0eb5279caa90aea4c0cd499a00f",
        "signatures": [],
        "confirmations": 4244841,
        "asset": {}
    }],
    "count": "1"
}

```

### fromHeight

### toHeight

### minAmount

### maxAmount

### senderId

### recipientId

### inId

### type


## Available parameters for Blocks Filter

### blockId

### generatorPublicKey

### height


## Available options

### limit

### offset

### orderBy





Block id of transaction (String)


Example:

blockId=7917597195203393333

Will show transactions in block 7917597195203393333

fromHeight: Starting height of transaction (integer)
Example:

fromHeight=1000

Will show transactions starting from block with height 1000

toHeight: Finishing height of transaction (integer)
Example:

toHeight=2000

Will show transactions ending at block with height 2000

minAmount: Transactions with amount not less than specified. Integer value of 1/10^8 tokens (1 ADM = 100000000).
Example:

minAmount=5000000

Will show transactions with minimum transferred amount of 0.5 ADM

Example:

minAmount=1

Will show all token transfer transactions (including both direct transfers, and In-Chat transfers)

maxAmount: Transactions with amount not more than specified. Integer value of 1/10^8 tokens (1 ADM = 100000000).
Example:

maxAmount=5000000

Will show transactions with maximum transferred amount of 0.5 ADM

senderId: Sender address (String)
Example:

senderId=U15423595369615486571

Will show transactions sent from address U15423595369615486571

recipientId: Recipient address (String)
Example:

recipientId=U18322695495053155871

Will show transactions sent to address U18322695495053155871

inId: Recipient or sender address (String)
Example:

inId=U15423595369615486571

Will show transactions from or to address U15423595369615486571

type: Transaction type (Number)
Example:

type=8

Will show transactions with type 8 only (messages and In-Chat ADM transfers transactions).

If type is not set, query will choose all types of transactions. You can learn more about ADAMANT transaction types in API-10.



If you need to get information filtered by any parameter from several you have to use 






NOTE. By default all parametres joined with logistic "OR"  To join with "AND" you need to use combination *&and:* between parameters 

***

