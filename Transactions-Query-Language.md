To expand opportunities of interaction with transactions you may use available parametres (separately or all together at once) below.

### [ Filter variations](#Filter-variations)

* [Filter by one parameter](#Filter-by-one-parameter)
* [Filter by several parameters](#Filter-by-several-parameters)
* [Filter by several parameters at the same time](#Filter-by-several-parameters-at-the-same-time)

### [ Available parameters for Transaction Filter](#Available-parameters-for-Transaction-Filter)

* [blockId](#blockId)
* [fromHeight](#fromHeight)
* [toHeight](#toHeight)
* [minAmount](#minAmount)
* [maxAmount](#maxAmount)
* [senderId](#senderId)
* [recipientId](#recipientId)
* [inId](#inId)
* [type](#type)

### [ Available parameters for Blocks Filter](#Available-parameters-for-Blocks-Filter)

* [blockId](#blockId-for-block)
* [generatorPublicKey](#generatorPublicKey)
* [height](#height)

### [ Available options](#Available-options)

* [limit](#limit)
* [offset](#offset)
* [orderBy](#orderBy)

***

# Filter variations

## Filter by one parameter

If you need get list of transactions from list of transactions filtered by only one parameter you can send *GET* request to endpoint *api/transactions* or *api/blocks* with determining *?* and parameter at end. The parameter must have valid form and should not be empty.


### Syntax:

```
GET http://[node address]/[endpoint]?parameter={parameter value}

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
GET http://[node address]/[endpoint]?parameter1={parameter1 value}&parameter2={parameter2 value}&parameter3={parameter3 value}...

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
GET http://[node address]/[api/transactions]?parameter1={parameter1 value}&and:parameter2={parameter2 value}&and:parameter3={parameter3 value}...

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

### `blockId`

**Purpose:** show all transactions in block

**Format:** String

**Example**
```
http://endless.adamant.im/api/transactions?blockId=7917597195203393333
```

**Answer example**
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

### `fromHeight`

**Purpose:** show transactions starting from block with height

**Format:** Integer

**Example**
```
http://endless.adamant.im/api/transactions?fromHeight=10336065
```

**Answer example**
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

### `toHeight`

**Purpose:** show transactions ending at block with height

**Format:** Integer

**Example**
```
http://endless.adamant.im/api/transactions?toHeight=11
```

**Answer example**
```
{
   "success": true,
    "nodeTimestamp": 59013371,
    "transactions": [{
        "id": "9356000252801394663",
        "height": 1,
        "blockId": "13096746075322409574",
        "type": 0,
        "timestamp": 0,
        "senderPublicKey": "2efef768fc41949aaf5124d7a3663ae843fec87c930494ce37a54d83383b634d",
        "senderId": "U13113937065479682572",
        "recipientId": "U2065436277795836384",
        "recipientPublicKey": null,
        "amount": 392000000000000,
        "fee": 0,
        "signature": "d61793303db6c1daa813903a4473f10d0b2f5ab965d2da4b6416bfd3a4482777645bdbca04d3ba89e0e21f96bb01bdf443c354b53991c7a1542626e4b345e804",
        "signatures": [],
        "confirmations": 10336800,
        "asset": {}
    }, {
        "id": "8492900626240055298",
        "height": 1,
        "blockId": "13096746075322409574",
        "type": 0,
        "timestamp": 0,
        "senderPublicKey": "2efef768fc41949aaf5124d7a3663ae843fec87c930494ce37a54d83383b634d",
        "senderId": "U13113937065479682572",
        "recipientId": "U8842529089226485961",
        "recipientPublicKey": null,
        "amount": 392000000000000,
        "fee": 0,
        "signature": "7e0e97d0c7bd998038525fc8a0b6f8e8199b5e2cea14957bb6d6cb84c87a92e61bca1094401d5034b25cc608919b0e568205549c0ffd0a654ad0e6e9514f7a0e",
        "signatures": [],
        "confirmations": 10336800,
        "asset": {}
    },...],
    "count": "207"
}

```
 
### `minAmount`

**Purpose:** show transactions with amount not less than specified

**Format:** Integer value of 1/10^8 tokens (1 ADM = 100000000).

**Example**
```
http://endless.adamant.im/api/transactions?minAmount=1000000000000001
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59013500,
    "transactions": [{
        "id": "6972201650734165455",
        "height": 1,
        "blockId": "13096746075322409574",
        "type": 0,
        "timestamp": 0,
        "senderPublicKey": "2efef768fc41949aaf5124d7a3663ae843fec87c930494ce37a54d83383b634d",
        "senderId": "U13113937065479682572",
        "recipientId": "U7047165086065693428",
        "recipientPublicKey": "1e214309cc659646ecf1d90fa37be23fe76854a76e3b4da9e4d6b65a718baf8b",
        "amount": 7350000000000000,
        "fee": 0,
        "signature": "043a35696033bdc4b9c7e675430eef4b94b9f4105cd47dd3355d5884164ec5cdfbdb4a5d653879e6b1e60acea1744d5d81361b1ad8925d02832a7833b0797f08",
        "signatures": [],
        "confirmations": 10336825,
        "asset": {}
    }],
    "count": "1"
}

```

### `maxAmount`

**Purpose:** show transactions with amount not more than specified.

**Format:** Integer value of 1/10^8 tokens (1 ADM = 100000000).

**Example**
```
http://endless.adamant.im/api/transactions?maxAmount=50000000
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59013667,
    "transactions": [{
        "id": "13422328629896759269",
        "height": 5082721,
        "blockId": "727325272756899679",
        "type": 8,
        "timestamp": 32587103,
        "senderPublicKey": "3d6393c773fefccf00327d5a6af519d637aeb77398f5073818f439cc620c9b97",
        "senderId": "U7177493685446622569",
        "recipientId": "U4060162283417375112",
        "recipientPublicKey": "59bac7f323826b2408192e9fa63663869db8f53b1201933c946b4ce9cda768fa",
        "amount": 0,
        "fee": 100000,
        "signature": "b3a8a30a5b04b9c3109d7f375da797b95c4a06e6175c00db6bc9e7d44c0485368a62a4bb6a87cd2fd6b62613e58132b0974c2e15255b87c698b2921d1a2f6c0f",
        "signatures": [],
        "confirmations": 5254139,
        "asset": {}
    }, {
        "id": "11541297503246254050",
        "height": 5096242,
        "blockId": "8904769501304915094",
        "type": 9,
        "timestamp": 32654712,
        "senderPublicKey": "d0fd22145e9edd382b773cc28960fb9d341129f3c07118c537dc113a7827163c",
        "senderId": "U2478786381333368356",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "3e6484962cd89dad3239bf91de8dc0c4ea55a5a7a59da35bbe7553092a0246aa87360d53819a34736d26bc227a0aa58491a8eb0209dd4fc08d261b0434082b0e",
        "signatures": [],
        "confirmations": 5240618,
        "asset": {}
    },...],
    "count": "241710"
}

```

### `senderId`

**Purpose:** show transactions sent from specified address

**Format:** String.

**Example**
```
http://endless.adamant.im/api/transactions?senderId=U15423595369615486571
```

**Answer example**
```
{ 
	"success": true,
    "nodeTimestamp": 59013823,
    "transactions": [{
        "id": "10429706979934518441",
        "height": 5108775,
        "blockId": "5431711072491689400",
        "type": 0,
        "timestamp": 32717530,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U8975383285677847101",
        "recipientPublicKey": "184a283784bec4d20d6150696abeeeb4d6d8a242edcbcad6578bf2663590cc05",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "e0c2e987cf5aca1a470b73254e2d2e3c5c89f5a755d83b2c9553a4e95749bba4b4c7fc1e0a542ad33ff62dea294b660f407ea0b4862e8ff3a0171ad7a8264504",
        "signatures": [],
        "confirmations": 5228116,
        "asset": {}
    }, {
        "id": "17739466841530771422",
        "height": 5126674,
        "blockId": "11181290959673195229",
        "type": 0,
        "timestamp": 32807311,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U15139911719960170804",
        "recipientPublicKey": "8fedb230d3733153edb2f7f78f604ae817562dd1b80239f05ca40a3049251f60",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "bc1a0cc0d480e9d8de5bca5691ba883edf2292e64b873f9858c19530582b4cbfbd056c91a71af13429bc872dd093b826321324d2bfdf2d62f96631d683861009",
        "signatures": [],
        "confirmations": 5210217,
        "asset": {}
    },...],
    "count": "107711"
}

```

### `recipientId`

**Purpose:** show transactions sent to specified address

**Format:** String.

**Example**
```
http://endless.adamant.im/api/transactions?recipientId=U15423595369615486571
```

**Answer example**
```
{ 
    "success": true,
    "nodeTimestamp": 59013901,
    "transactions": [{
        "id": "4217767741030462211",
        "height": 1,
        "blockId": "13096746075322409574",
        "type": 0,
        "timestamp": 0,
        "senderPublicKey": "2efef768fc41949aaf5124d7a3663ae843fec87c930494ce37a54d83383b634d",
        "senderId": "U13113937065479682572",
        "recipientId": "U15423595369615486571",
        "recipientPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "amount": 784000000000000,
        "fee": 0,
        "signature": "8a2886180d86550b4d2d55e7ed2de0a5961f82aa453287d59438ec67436387a0fc77a56235f6e41a44e41ccb13e5b3dc297ce6095af3451f42fccd504de1dc06",
        "signatures": [],
        "confirmations": 10336906,
        "asset": {}
    }, {
        "id": "13835563595581593272",
        "height": 118228,
        "blockId": "1820693855800893848",
        "type": 8,
        "timestamp": 7414403,
        "senderPublicKey": "231b4c5a5281786f98e93e77a0dd936b8b07b3084be15f83bc14f2cce20da2ef",
        "senderId": "U16878403855116896021",
        "recipientId": "U15423595369615486571",
        "recipientPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "amount": 0,
        "fee": 500000,
        "signature": "283a283b9b3b36fd74161dcf66de9dd0cc28d37ba540a8b3252864dffe2ecda4801855b7678a90b958f3ae3af95da569025e8e8d2bf4803abcdd220bd4b7490f",
        "signatures": [],
        "confirmations": 10218679,
        "asset": {}
    },...],
    "count": "549"
}

```

### `inId`

**Purpose:** show transactions sent to or from specified address

**Format:** String.

**Example**
```
http://endless.adamant.im/api/transactions?inId=U100739400829575109
```

**Answer example**
```
{ 
	"success": true,
    "nodeTimestamp": 59014032,
    "transactions": [{
        "id": "12541571151210449602",
        "height": 5327314,
        "blockId": "3681334137379338502",
        "type": 9,
        "timestamp": 33812568,
        "senderPublicKey": "20816725ba6861f401848fff53165865d1fd23fa812db3ebffae3e63ebf56377",
        "senderId": "U100739400829575109",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "0f0f2cb2610ece1c706442fffe0a7dc7e4c8f00e37fc8d6f3779379c52a32fe2d80a74de0a66477ec7e01bb18484d178196b1e58a237152917cfc59b830ed603",
        "signatures": [],
        "confirmations": 5009619,
        "asset": {}
    }, {
        "id": "6578452630178600777",
        "height": 5327311,
        "blockId": "911237700173700539",
        "type": 0,
        "timestamp": 33812560,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U100739400829575109",
        "recipientPublicKey": "20816725ba6861f401848fff53165865d1fd23fa812db3ebffae3e63ebf56377",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "f0dbd2935844780db2c9edf273ef603bb7f07f469f357ad13474142920ea57d7bd0b0526353e7b40fcd7698cb29fcd2c4bcf27f0e0eff4488ade8d3a8700310b",
        "signatures": [],
        "confirmations": 5009622,
        "asset": {}
    }],
    "count": "2"
}

```

### `type`

**Purpose:** show transactions with specified type

**Format:** Number.

***
**NOTE** If type is not set, query will choose all types of transactions. You can learn more about [ADAMANT transaction types in API-10](#https://aips.adamant.im/AIPS/aip-10).

***

**Example**
```
http://endless.adamant.im/api/transactions?type=8
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59014154,
    "transactions": [{
        "id": "554943794729344040",
        "height": 5328787,
        "blockId": "7022118307211530516",
        "type": 8,
        "timestamp": 33819933,
        "senderPublicKey": "749511d25967d65269163884865515bcb02522f9228a256b10d1fc79bc1327c6",
        "senderId": "U8423896773651025500",
        "recipientId": "U8423896773651025500",
        "recipientPublicKey": "749511d25967d65269163884865515bcb02522f9228a256b10d1fc79bc1327c6",
        "amount": 0,
        "fee": 100000,
        "signature": "fe800f33236c3f3c830eb579e1af32d941fd9eaa7b1373e73ec11555828927cc83911b1c87432bd8108faa95ed1d91aa55ec1317e0998e9ad00af43fbabbea01",
        "signatures": [],
        "confirmations": 5008170,
        "asset": {}
    }, {
        "id": "1092268056704363360",
        "height": 5334863,
        "blockId": "17061274561723650737",
        "type": 8,
        "timestamp": 33850338,
        "senderPublicKey": "619dd8d46dc2196a3965fcb3ecb669640ed16420095184672f74b1b2f9616953",
        "senderId": "U7222635067059545877",
        "recipientId": "U11163081294512846715",
        "recipientPublicKey": "4913f6608c4c79c7fd91d2dc9a0ac7f09530c78ca719bdf11bd548a1b896af19",
        "amount": 0,
        "fee": 100000,
        "signature": "45f2d8ed7e62213eabdf4464e1364c96d547d3f25acc9349085741b62696c27e153c33ca409e9921247980186702c795b9622956239f7d8cd874eaf06cbf7906",
        "signatures": [],
        "confirmations": 5002094,
        "asset": {}
    },...],
    "count": "153035"
}

```

## Available parameters for Blocks Filter

### `blockId` for block

**Purpose:** show all transactions in block

**Format:** String

**Example**
```
http://endless.adamant.im/api/transactions?blockId=7917597195203393333
```

**Answer example**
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

### `generatorPublicKey`

**Purpose:** returns blocks forged by delegate with pointed publicKey 

**Format:** PublicKey of block generator

**Example**
```
http://endless.adamant.im/api/blocks?generatorPublicKey=150d638714f65845b50f1ff58f3da2c2baa3a1dc8bf59a9884c10da5a8e951c6
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59014635,
    "blocks": [{
        "id": "15650075044348569883",
        "version": 0,
        "timestamp": 59014125,
        "height": 10336951,
        "previousBlock": "4496796749288673588",
        "numberOfTransactions": 1,
        "totalAmount": 0,
        "totalFee": 100000,
        "reward": 45000000,
        "payloadLength": 223,
        "payloadHash": "3c63098d6cf6d24a8f1e2802524f22ebd145fe48f6fa71c7a9f605524b6a140c",
        "generatorPublicKey": "150d638714f65845b50f1ff58f3da2c2baa3a1dc8bf59a9884c10da5a8e951c6",
        "generatorId": "U18276465230173134879",
        "blockSignature": "8b3a796cfb05207afaf5c7a9acda650682fd6a33fce5ec9dffe1fa824e4caa91cb071c48e762fa533a9fb2f68b3601bb6105ea21ba12756a22533e41aea0dc0d",
        "confirmations": 102,
        "totalForged": "45100000"
    }, {
        "id": "7962401563611346691",
        "version": 0,
        "timestamp": 59013875,
        "height": 10336901,
        "previousBlock": "15233497901634848652",
        "numberOfTransactions": 1,
        "totalAmount": 0,
        "totalFee": 100000,
        "reward": 45000000,
        "payloadLength": 285,
        "payloadHash": "738e6cac26808bc58556bca0fbfaa22e95702599ac2ef1e52ec401834e43c333",
        "generatorPublicKey": "150d638714f65845b50f1ff58f3da2c2baa3a1dc8bf59a9884c10da5a8e951c6",
        "generatorId": "U18276465230173134879",
        "blockSignature": "c9c808fd8c00c3161a13ec0e102a4d5faf95a38cc1be6b4ad760f2ef6a4963aa996e005bbc9d875ea76781badcc8a1eae1f14e8913ec9557bc620a9dbc9a0406",
        "confirmations": 152,
        "totalForged": "45100000"
    },...],
    "count": "101211"
}

```

### `height`

**Purpose:** show block with pointed height

**Format:** Integer

**Example**
```
http://endless.adamant.im/api/blocks?height=100
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59014765,
    "blocks": [{
        "id": "2899767744046055297",
        "version": 0,
        "timestamp": 6823725,
        "height": 100,
        "previousBlock": "9018959915453088458",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 0,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "beb6119be3208d997cd2e3d87098288e795f5b3fd4bfcae339398c4ab55f7c6d",
        "generatorId": "U2354028148571205410",
        "blockSignature": "f4f05f03809fb62c90e8c87fab50d631b3066e1b74b2ec7eb3f2a4552d10a71a63d0de451a22ac6c4156d6e66a4a9a9e3c1c207f302c182e2bfa63f7a8d72201",
        "confirmations": 10336979,
        "totalForged": "0"
    }],
    "count": 1
}

```

## Available options

Additionall request options 

### `limit`

**Purpose:** Limit of transactions count returned in response. Default is 20. 

**Format:** Number

**Example**
```
http://endless.adamant.im/api/transactions?limit=2
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59014983,
    "transactions": [{
        "id": "12309415082542830652",
        "height": 5322329,
        "blockId": "4774208042057725270",
        "type": 0,
        "timestamp": 33787631,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U16460301374462971563",
        "recipientPublicKey": "e9b08c81e51ee38b61693259d66a0b6210fa0e3c1defe5a5b6ccb388c211eeeb",
        "amount": 10000000,
        "fee": 50000000,
        "signature": "82e97940e6326f725b343d557bece05de6a957aac6cbf4b9a94c00314cf05bc5c23949a0397500d3bb8f170f297ccb2ff357cc2756a40c9b8deb6cbf1a6ced0c",
        "signatures": [],
        "confirmations": 5014794,
        "asset": {}
    }, {
        "id": "554943794729344040",
        "height": 5328787,
        "blockId": "7022118307211530516",
        "type": 8,
        "timestamp": 33819933,
        "senderPublicKey": "749511d25967d65269163884865515bcb02522f9228a256b10d1fc79bc1327c6",
        "senderId": "U8423896773651025500",
        "recipientId": "U8423896773651025500",
        "recipientPublicKey": "749511d25967d65269163884865515bcb02522f9228a256b10d1fc79bc1327c6",
        "amount": 0,
        "fee": 100000,
        "signature": "fe800f33236c3f3c830eb579e1af32d941fd9eaa7b1373e73ec11555828927cc83911b1c87432bd8108faa95ed1d91aa55ec1317e0998e9ad00af43fbabbea01",
        "signatures": [],
        "confirmations": 5008336,
        "asset": {}
    }],
    "count": "242163"
}

```

### `offset`

**Purpose:** Offset to returned transactions list. Default is 0.

**Format:** Number

**Example**
```
http://endless.adamant.im/api/blocks?Offset=1
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59015095,
    "blocks": [{
        "id": "4403452498828439132",
        "version": 0,
        "timestamp": 59015090,
        "height": 10337144,
        "previousBlock": "5372133442211301949",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 45000000,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "f3fddc1ed168dff7d658bc93a13e8954b310367718d7c55d0635ffeb5e7b8636",
        "generatorId": "U8782236344013228528",
        "blockSignature": "b3ac5144c5799007a2e16f3a339c286ec8bc21a1ff97016daf04f8bfb309524b29f32725580dcf8b8b887f20fd6fbf4c05832be751ea4f2deafd05599f2cbf04",
        "confirmations": 1,
        "totalForged": "45000000"
    }, {
        "id": "5372133442211301949",
        "version": 0,
        "timestamp": 59015085,
        "height": 10337143,
        "previousBlock": "7164439450779007469",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 45000000,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "09f155f6a6a54c96a467c341f5c5975ca36c8aaed888a7a40919fc5dc8e37f25",
        "generatorId": "U17660983773396156513",
        "blockSignature": "44a58e3521720b1ae7e9c095f99b63abe8ffec85215b5c2943925cc51cb46da45f59293d9473b3cd633e6a5b46019cf11092fbd8be7c6d5f590c4bdf376be908",
        "confirmations": 2,
        "totalForged": "45000000"
    },...],
 }

```

### `orderBy`

**Purpose:** ordering transactions by specified parameter by desc or asc

**Format:** String

***
**NOTE** Between parameter's type and order sigd set ":"

***

**Example**
```
http://endless.adamant.im/api/transactions?orderBy=timestamp:desc
```

**Answer example**
```
{
    "success": true,
    "nodeTimestamp": 59015251,
    "transactions": [{
        "id": "7025086309471526307",
        "height": 10337166,
        "blockId": "13269183577823091774",
        "type": 8,
        "timestamp": 59015190,
        "senderPublicKey": "e3b05ee8716551e6ba8ed689423ba599feb8d6ab77f75e5dc0b4c5e4bcbdbac7",
        "senderId": "U2308777987008957592",
        "recipientId": "U16909039249616710117",
        "recipientPublicKey": "aa8c981b599ac3a25500090cfac0422bc7577188d55d2dc6ca46705ca7e16601",
        "amount": 0,
        "fee": 100000,
        "signature": "514c84bdca251bdd1826e225c21bb7b45e13415faa68fd77c3a9fb8e6db176387cdf0dad06a344c009228a0128487d836a7da08b43d129b54be9113f2ce32a0a",
        "signatures": [],
        "confirmations": 10,
        "asset": {}
    }, {
        "id": "17600259266579546728",
        "height": 10337166,
        "blockId": "13269183577823091774",
        "type": 8,
        "timestamp": 59015188,
        "senderPublicKey": "e3b05ee8716551e6ba8ed689423ba599feb8d6ab77f75e5dc0b4c5e4bcbdbac7",
        "senderId": "U2308777987008957592",
        "recipientId": "U4849441878609670165",
        "recipientPublicKey": "300e2ccd4bff6304cd5bc94824c0f0d8e8693592f8deaa2b2b599ebb15f0232a",
        "amount": 0,
        "fee": 100000,
        "signature": "aa818f851713e3f26cbace2f46a4c34226fe1a982b4dbe0c2c5961d8f6925d36b30287ced0ee9d271e9878736b57d89ce1872941b2fa7cb646d3823325a82507",
        "signatures": [],
        "confirmations": 10,
        "asset": {}
    },...],
    "count": 242188
}

```

