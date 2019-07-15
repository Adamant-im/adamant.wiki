### [ Account](#Account)

Endpoints intended to interact with ADAMANT accounts.

* [Get Account Information from Address](#Get-Account-Information-from-Address)
* [Get Account Information by Public Key](#Get-Account-Information-by-Public-Key)
* [Get Account Balance](#Get-Account-Balance)
* [Get Account Public Key](#Get-Account-Public-Key)
* [Get Vote Data Of An Account](#Get-Vote-Data-Of-An-Account)
***

### [ Blocks](#Blocks)

List of endpoints giving information of blocks in ADAMANT chain. 

* [Get Blocks](#Get-Blocks)
* [Get Block by Id](#Get-Block-by-Id)
***

### [ Delegates](#Delegates)

Endopoints usefull in working with delegate system of ADAMANT blockchain.

* [Get Delegates](#Get-Delegates)
* [Search for Delegate](#Search-for-Delegates)
* [Get Delegates Count](#Get-Delegates-Count)
* [Get Voters](#Get-Voters)
* [Get Forged Amount by Account](#Get-Forged-Amount-by-Account)
* [Get Next Forgers](#Get-Next-Forgers)
***

### [ Loader](#Loader)

/////////////////////////////////////////////////////

* [Get Loading Status](#Get-Loading-Status)
* [Get Synchronization Status](#Get-Synchronization-Status)
* [Get Block Receipt Status](#Get-Block-Receipt-Status)
***

### [ Nodes and Blockchain](#Nodes-and-Blockchain)

List of endpoints needfull in work with ADAMANT chain in general.

* [Get Nodes List](#Get-Nodes-List)
* [Get Node Version](#Get-Node-Version)
* [Get Blockchain Broadhash](#Get-Blockchain-Broadhash) 
* [Get Blockchain Epoch](#Get-Blockchain-Epoch) 
* [Get Blockchain Height](#Get-Blockchain-Height)
* [Get Blockchain Fee](#Get-Blockchain-Fee)
* [Get Blockchain Milestone](#Get-Blockchain-Milestone)
* [Get Blockchain Nethash](#Get-Blockchain-Nethash)
* [Get Blockchain Reward Schedule](#Get-Blockchain-Reward-Schedule)
* [Get Total Supply of ADAMANT Tokens](#Get-Total-Supply-of-ADAMANT-Tokens)
* [Get network status of ADAMANT Blockchain](#Get-network-status-of-ADAMANT-Blockchain)
* [Get Node Information](#Get-Node-Information)
* [Get Blockchain Fees Schedule](#Get-Blockchain-Fees-Schedule)
***

### [ Transactions](#Transactions)

Contains endpoints usefull to interact with transactions of ADAMANT blockchain.

* [Get List of Transactions](#Get-List-of-Transactions)
* [Get Transaction by Id](#Get-Transaction-by-Id)
* [Register Transaction](#Register-Transaction)
* [Get Specific Unconfirmed Transaction](#Get-Specific-Unconfirmed-Transaction)
* [Get Specific Unconfirmed Transactions](#Get-Specific-Unconfirmed-Transactions)
***

### [ States](#States)

/////////////////////////////////////////

* [Get States by id](#Get-States-by-id) 
***

### [ Chats](#Chats)

List of endpoints intended to work with chats and chatrooms in ADAMANT blockchain. 

* [Chat list](#Chat-list) 
***

# Account

Endpoints intended to interact with ADAMANT accounts.

## Get Account Information from Address

### Description
One of the ways to get actual account's information in ADAMANT blockchain. In this way you need to send *GET* request on *accounts* endpoint with ADAMANT address as parameter.
As a response you'll get such data as:

* `address` — ADAMANT address starting with `U`, string
* `unconfirmedBalance` — balance of ADAMANT account, which includes unconfirmed transactions
* `balance` — actual confirmed balance of ADAMANT account
* `publicKey` — 256 bit public key of ADAMANT address in hex format, string

### Endpoint Format
```
GET /api/accounts?address={ADAMANT address}
```

### Example
```
GET http://endless.adamant.im/api/accounts?address=U777355171330060015
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58030181,
    "account": {
        "address": "U777355171330060015",
        "unconfirmedBalance": "4509718944753",
        "balance": "4509718944753",
        "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34",
        "unconfirmedSignature": 0,
        "secondSignature": 0,
        "secondPublicKey": null,
        "multisignatures": [],
        "u_multisignatures": []
    }
}
```

## Get Account Information by Public Key

### Description
One of the ways to get actual account's information in ADAMANT blockchain. In this way you need to send *GET* request on *accounts* endpoint with public key of [ADAMANT account](#Account) as parameter.

### Endpoint Format
```
GET /api/accounts?publicKey={publicKey} 
```

### Example
```
GET http://endless.adamant.im/api/accounts?publicKey=a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58665858,
    "account": {
        "address": "U777355171330060015",
        "unconfirmedBalance": "4509718944753",
        "balance": "4509718944753",
        "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34",
        "unconfirmedSignature": 0,
        "secondSignature": 0,
        "secondPublicKey": null,
        "multisignatures": [],
        "u_multisignatures": []
    }
}
```
## Get Account Balance

### Description
If you need to know only such specific information about ADAMANT account as balances, you can request endpoint *accounts/getBalances* with known ADAMANT address by using method *GET*. In this way you'll get *balance* and *unconfirmedBalance* of account.

### Endpoint Format
```
GET /api/accounts/getBalance?address={ADAMANT address}
```

### Example
```
GET http://endless.adamant.im/api/accounts/getBalance?address=U777355171330060015
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58043462,
    "balance": "4453802755711",
    "unconfirmedBalance": "4453802755711"
}
```

## Get Account Public Key

### Description

If you need in publicKey of ADAMANT account you can get it from endpoint *accounts/getPublicKey* with ponting ADAMANT address as parameter by using method GET.

### Endpoint Format
```
GET /api/accounts/getPublicKey?address={ADAMANT address}
```

### Example
```
GET http://endless.adamant.im/api/accounts/getPublicKey?address=U777355171330060015
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58043820,
    "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34"
}
```

## Get Vote Data Of An Account

### Description
To get voting activity of ADAMANT account in delegate system you can use such endpoint as *accounts/delegates*. In this case you need to send GET request with trasfer as a parameter the ADAMANT address. In response you'll get a list of [delegates](#Get-Delegates) for whom ADAMANT account votes for.


### Endpoint Format
```
GET /api/accounts/delegates?address={ADAMANT address}
```

### Example
```
GET http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58044952,
    "delegates": [{
        "username": "million",
        "address": "U777355171330060015",
        "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34",
        "vote": "164286404703970",
        "votesWeight": "37611676759702",
        "producedblocks": 100493,
        "missedblocks": 297,
        "rate": 85,
        "rank": 85,
        "approval": 0.37,
        "productivity": 99.71
    }]
}
```

***
# Blocks

List of endpoints giving information of blocks in ADAMANT chain. 

## Get Block by Id

### Description
In case you need to know full information about special block of ADAMANT chain you may refer to endpoint *blocks/get?id* by using method GET. In this way you have to set point block's id as parameter of request. In the event of success response you'll get such information of block as:

* `id` —  reversed first 8 bytes of SHA256 hash of signed block header
* `version` — 
* `timestamp` — 32 bit integer epoch timestamp (in seconds starting from Sep 02 2017 17:00:00 GMT+0000). Epoch of adding block in chain 
* `height` — block's position in ADAMANT blockchain
* `previousBlock` — id of previous block in ADAMANT blockchain relative to current
* `numberOfTransactions` — 
* `totalAmount` — 
* `totalFee` — 
* `reward` — reward for forging of block
* `payloadLength` — 
* `payloadHash` — 
* `generatorPublicKey` — public key of [ADAMANT address](#Account) whom generated the block
* `generatorId` — [ADAMANT address](#Account) whom generated the block
* `blockSignature` — 
* `confirmations` — count of confirmations
* `totalForged` — 


### Endpoint Format
```
GET /api/blocks/get?id={block's id}
```

### Example
```
GET http://endless.adamant.im/api/blocks/get?id=17949007041508534651
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58046660,
    "block": {
        "id": "17949007041508534651",
        "version": 0,
        "timestamp": 57207140,
        "height": 9978144,
        "previousBlock": "14447531306664390379",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 45000000,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f",
        "generatorId": "U13474064063586865273",
        "blockSignature": "b6be713a5e619204c68d7a1ae69219d0f81a025c866fb5e0e6a2b3d4cab54bfc3397204ff628f0d5a03e278533f16bf9eda90fe6d49d6d229cfadad693185d06",
        "confirmations": 167038,
        "totalForged": "45000000"
    }
}
```

## Get Blocks

### Description

If you need to get full list of [blocks](#blocks) of ADAMANT chain you can send requst *GET* to endpoint *blocks* without any detalization. In case of success request you'll receive actual list of first 100 blocks of chain in JSON format.

### Endpoint Format
```
GET /api/blocks
```

### Example
```
GET http://endless.adamant.im/api/blocks
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58045353,
    "blocks": [{
        "id": "15416108601994762552",
        "version": 0,
        "timestamp": 58045350,
        "height": 10144920,
        "previousBlock": "16611488400968379374",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 45000000,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "7f4697859d3ff3a0196d1092b525a6565f427361406182d6a1f7500f16371a60",
        "generatorId": "U11788972648641670458",
        "blockSignature": "586b57db36f05990d83b568da59a3abb8f2a3cf3401e4db66b8145fab4bdf4067b05a0d51197161640bd6c2091609eec5b0ec8f2ad6dfb450f5e433601089001",
        "confirmations": 1,
        "totalForged": "45000000"
    }, {
        "id": "16611488400968379374",
        "version": 0,
        "timestamp": 58045345,
        "height": 10144919,
        "previousBlock": "17869865393675106520",
        "numberOfTransactions": 0,
        "totalAmount": 0,
        "totalFee": 0,
        "reward": 45000000,
        "payloadLength": 0,
        "payloadHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "generatorPublicKey": "6d8004c56928fa5f42ff739dc2b9bb3562b62c5f9a16f5abcfedbdd83481bb32",
        "generatorId": "U15874113746950200763",
        "blockSignature": "56439af79e087c07b558a919f1276aa8d637c55acc3b36267deca7e824bbe96161aec4c8edd8d9fa1a447cb08beb56fc13e8ae7cb5171b32161c6fa2a716680b",
        "confirmations": 2,
        "totalForged": "45000000"
    }, ...]
}
```

***
# Delegates

Endopoints usefull in working with delegate system of ADAMANT blockchain.

## Get Delegates	

### Description
You can get list of [ADAMANT addresses](#Account) registered at ADAMANT's delegate system as delegate by sending *GET* request to endpoint *delegates* without any detalization. As a success result returns list of 101 first delegates in JSON-formated and total count of delegates at final.

Each block of delegate presented by:
* `username` — unique delegate's nickname, string  
* `address` — [ADAMANT addresses](#Account) registered at ADAMANT's delegate system as delegate
* `publicKey` — publick key of delegate's [ADAMANT addresses](#Account)
* `vote` — 
* `votesWeight` — vote weight by number of votes ([Read more](#https://medium.com/adamant-im/dpos-explained-simply-15a407ec7ebe) info about delegate system)
* `producedblocks` — count of produced blocks
* `missedblocks` — count of missed blocks
* `rate` — current position at list of delegates
* `rank` — current position at list of delegates
* `approval` — share of votes of all votes at system 
* `productivity` — productivity of delegate 
 
### Endpoint Format
```
GET /api/delegates 
```

### Example
```
GET http://endless.adamant.im/api/delegates 
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58048205,
    "delegates": [{
        "username": "windows",
        "address": "U1467838112172792705",
        "publicKey": "cc1ca549413b942029c4742a6e6ed69767c325f8d989f7e4b71ad82a164c2ada",
        "vote": "244391227927171",
        "votesWeight": "96003076762460",
        "producedblocks": 41627,
        "missedblocks": 459,
        "rate": 1,
        "rank": 1,
        "approval": 0.94,
        "productivity": 98.91
    }, {
        "username": "safe",
        "address": "U11788972648641670458",
        "publicKey": "7f4697859d3ff3a0196d1092b525a6565f427361406182d6a1f7500f16371a60",
        "vote": "120080526776018",
        "votesWeight": "78389592984272",
        "producedblocks": 53516,
        "missedblocks": 40,
        "rate": 2,
        "rank": 2,
        "approval": 0.77,
        "productivity": 99.93
    },....],
    "totalCount": 254
}
```

## Search for Delegates	

### Description
Alongside with traditional work with delegate's account as an [ADAMANT account](#Account) you can make a search for ADAMANT's delegate by parameter *username* (full or part). To use this opportunity you need to send *GET* request to endpoint *delegates/search* and set as a parameter *q* searching string. As a result you'll get list of delegates in [standart form](#Get-Delegates) plus fields:
* `voters_cnt` — count of ADAMANT accounts whom votes for delegate
* `register_timestamp` — 

### Endpoint Format
```
GET /api/delegates/search?q={searchCriteria}
```

### Example
```
GET http://endless.adamant.im/api/delegates/search?q=ly
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58048977,
    "delegates": [{
        "rank": 90,
        "username": "lynx",
        "address": "U11651572364276578835",
        "publicKey": "ef5e78a3d02e6d82f4ac0c5b8923c1b86185bd17c27c9ac027c20ec62db79a84",
        "vote": "165822120828934",
        "votesWeight": "37010830605858",
        "producedblocks": 24269,
        "missedblocks": 81,
        "approval": 1.63,
        "productivity": 99.67,
        "voters_cnt": 12,
        "register_timestamp": 45523238
    }, {
        "rank": 138,
        "username": "truly",
        "address": "U5341484442225629606",
        "publicKey": "8aad15185bd8a9bc6e690d11f9ca876bc9aa8223b21f198065124438e164e10d",
        "vote": "8712456793412",
        "votesWeight": "99328729204",
        "producedblocks": 61107,
        "missedblocks": 270,
        "approval": 0.09,
        "productivity": 99.56,
        "voters_cnt": 81,
        "register_timestamp": 0
    }]
}
```

## Get Delegates Count

### Description
You can get total count of delegates of ADAMANT's delegate system by sending *GET* request to endpoint */delegates/count*. The success response will contain total count of registrered delegates.

### Endpoint Format
```
GET /api/delegates/count
```

### Example
```
GET http://endless.adamant.im/api/delegates/count
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58049193,
    "count": 254
}
```

## Get Voters

### Description
You can get list of delegete's voters with help of endpoint *delegates/voters*. To use it you need to send *GET* request to endpoint with delegete's [publicKey](#Get-Account-Public-Key) as a parameter. Success response will contain:

* `username` — null or username of delegete in case it votes 
* `address` — voter's ADAMANT address
* `publicKey` — voter's ADAMANT public key
* `balance` — ADM balance of voter's ADAMANT wallet

### Endpoint Format
```
GET /api/delegates/voters?publicKey={publicKey}
```

### Example
```
GET http://endless.adamant.im/api/delegates/voters?publicKey=a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58049363,
    "accounts": [{
        "username": "leg",
        "address": "U12609717384103730908",
        "publicKey": "559418798f67a81b7f893aa8eab1218b9838a6b0bcd2bc8968c6d490ae0d5d77",
        "balance": "506697"
    }, {
        "username": "thunder",
        "address": "U3247657843720097949",
        "publicKey": "fc7151dcc08bda712c075fbfc524e10828bbbaad56ac4001cd3f5a9b93b2ea27",
        "balance": "507872"
    },
.....
}
```

## Get Forged Amount by Account	

### Description
Forging activity of delegete you can get from endpoint *delegates/forging/getForgedByAccount?generatorPublicKey* by using *GET* as a request method and seting as detalisation parameter *generatorPublicKey* known delegete's [publicKey](#Get-Account-Public-Key). On event success response you'll get information about:

* `fees` — 
* `rewards` — total sum of rewads made by delegate
* `forged` — total sum of forged ADM

### Endpoint Format
```
GET /api/delegates/forging/getForgedByAccount?generatorPublicKey={generatorPublicKey}
```

### Example
```
GET http://endless.adamant.im/api/delegates/forging/getForgedByAccount?generatorPublicKey=a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58051994,
    "fees": "586039475511",
    "rewards": "3943485000000",
    "forged": "4529524475511"
}
```

## Get Next Forgers

### Description
/////////////////////////

* `currentBlock` — 
* `currentBlockSlot` — 
* `currentSlot` — 
* `delegates` — 

### Endpoint Format
```
GET /api/delegates/getNextForgers
```

### Example
```
GET http://endless.adamant.im/api/delegates/getNextForgers
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58052115,
    "currentBlock": 10146268,
    "currentBlockSlot": 11610422,
    "currentSlot": 11610423,
    "delegates": ["677c6db63548c99674fed0571da522a6a9569d0c1da9669734a3625645519641", "150d638714f65845b50f1ff58f3da2c2baa3a1dc8bf59a9884c10da5a8e951c6", "134a5de88c7da1ec71e75b5250d24168c6c6e3965ff16bd71497bd015d40ea6a", "15855ee1244a12560af0159ccd3ee1461b13819030724fe80566466f3ea5f467", "464f7e220592c144a317345d31db10c51affb144a921f2f24b2525360203f44f", "54428cfd871bb75a37a9f81614039008bc4d0811b38f721a38c37fb535af407b", "6bd642386a561027e52d5339f78d5985539ab069ada280b96d81ed9591581439", "6db519ac5ff7c62f91616bb742228450dd2d570be350b106c9b420f11df0894b", "c0c580c3fb89409f32181fef58935f286f0c1bbf61bd727084ed915b3a4bc95b", "331d76a735ae7a2a671774fae4bf19a095d366a2a51da25020edd4007f99541c"]
}
```

***
# Loader

/////////////////////////////////////////////////////

## Get Loading Status

### Description
To get loading status

### Endpoint Format
```
GET /api/loader/status
```

### Example
```
GET http://endless.adamant.im/api/loader/status
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58052355,
    "loaded": true,
    "now": 10144343,
    "blocksCount": 0
}
```

## Get Synchronization Status

### Description
To get synchronization status

### Endpoint Format
```
GET /api/loader/status/sync
```

### Example
```
GET http://endless.adamant.im/api/loader/status/sync
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58052432,
    "syncing": false,
    "blocks": 0,
    "height": 10146332,
    "broadhash": "09f2f5614cf7209979dc1df2dd92d16aade904dae6c9b68bccaeb234647b3c18",
    "consensus": 94.32
}
```

## Get Block Receipt Status

### Description
Ping

### Endpoint Format
```
GET /api/loader/status/ping
```

### Example
```
GET http://endless.adamant.im/api/loader/status/ping
```

### Answer example
```
{
    "success": true
}
```

***
# Nodes and Blockchain

List of endpoints usefull in work with ADAMANT blockchain in general.

## Get Nodes List

### Description
If you needes in list of all nodes connected to ADAMANT blockchain you can get it with help of *GET* request to endpoint *peers*. As a resulte you'll have suchinformation about each available node:

* `ip` — ip address of remote machine were node running
* `port` — 
* `state` — 
* `os` — operation system of remote machine were node running
* `version` — actual version of node configuration 
* `broadhash` — 
* `height` — 
* `clock` — 
* `updated` — 
* `nonce` — 

### Endpoint Format
```
GET /api/peers
```

### Example
```
GET http://endless.adamant.im/api/peers
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58052600,
    "peers": [{
        "ip": "194.32.79.175",
        "port": 36666,
        "state": 2,
        "os": "linux4.15.0-36-generic",
        "version": "0.4.0",
        "broadhash": "3dfdf6c7bbaf7537eac9c70432f7ba1cae835b9b15e4ecd97e147616dde67e62",
        "height": 10146365,
        "clock": null,
        "updated": 1562424199553,
        "nonce": "jxXV6g0sHJhmDubq"
    }, {
        "ip": "144.217.93.8",
        "port": 36666,
        "state": 2,
        "os": "linux4.4.0-141-generic",
        "version": "0.4.0",
        "broadhash": "febfb2ac6fbf0a456fdb6a22d08e37dbe514e547ec7772a1f46c2d2595c89baa",
        "height": 10146364,
        "clock": null,
        "updated": 1562424195742,
        "nonce": "YngSDjA5MeUNk2iZ"
    },
...]
}
```

## Get Node Version

### Description
You can get actual version of node configuration by using *GET* request to endpoint *peers/version*. As a success response you'll get information:

* `version` — actual version of node configuration 
* `build` — 
* `commit` — 


### Endpoint Format
```
GET /api/peers/version
```

### Example
```
GET http://endless.adamant.im/api/peers/version
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58052984,
    "build": "",
    "commit": "b07aaf9580dffb5cc95cc65f303f6f1e5fca7d9c",
    "version": "0.5.2"
}
```

## Get Blockchain Broadhash

### Description
///////////////

### Endpoint Format
```
GET /api/blocks/getBroadhash
```

### Example
```
GET http://endless.adamant.im/api/blocks/getBroadhash
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58645139,
    "broadhash": "e1aedd2818679c174e3f6e31891c34f4069927f33f145e1b81fe5d978733e794"
}
```

## Get Blockchain Epoch

### Description
/////////////////

### Endpoint Format
```
GET /api/blocks/getEpoch
```

### Example
```
GET http://endless.adamant.im/api/blocks/getEpoch
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58646306,
    "epoch": "2017-09-02T17:00:00.000Z"
}
```

## Get Blockchain Height	

### Description
To get position of last generated block in ADAMANT blockchain you get send *GET* request to endpoint *blocks/getHeight* with any other detalisation.

### Endpoint Format
```
GET /api/blocks/getHeight
```

### Example
```
GET http://endless.adamant.im/api/blocks/getHeight
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047354,
    "height": 10145318
}
```

## Get Blockchain Fee

### Description
//////////////////////////////

### Endpoint Format
```
GET /api/blocks/getFee
```

### Example
```
GET http://endless.adamant.im/api/blocks/getFee
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58046803,
    "fee": 50000000
}
```

## Get Blockchain Milestone

### Description
///////////////////

### Endpoint Format
```
GET /api/blocks/getMilestone
```

### Example
```
GET http://endless.adamant.im/api/blocks/getMilestone
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047777,
    "milestone": 1
}
```

## Get Blockchain Nethash	

### Description
///////////////////////

### Endpoint Format
```
GET /api/blocks/getNethash
```

### Example
```
GET http://endless.adamant.im/api/blocks/getNethash
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047702,
    "nethash": "bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64"
}
```

## Get Blockchain Reward Schedule	

### Description
////////////////

### Endpoint Format
```
GET /api/blocks/getReward
```

### Example
```
GET http://endless.adamant.im/api/blocks/getReward
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047028,
    "reward": 45000000
}
```

## Get Total Supply of ADAMANT Tokens	

### Description
/////////////////////

### Endpoint Format
```
GET /api/blocks/getSupply
```

### Example
```
GET http://endless.adamant.im/api/blocks/getSupply
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047218,
    "supply": 10198038140000000
}
```

## Get network status of ADAMANT Blockchain

### Description
To get nessesary network information of ADAMANT blockchain at moment you neet to send *GET* request to endpoint *blocks/getStatus*. As a success resulte you'll get such information as: 

* [`broadhash`](#Get-Blockchain-Broadhash)
* [`epoch`](#Get-Blockchain-Epoch)
* [`height`](#Get-Blockchain-Height)
* [`fee`](#Get-Blockchain-Fee)
* [`milestone`](#Get-Blockchain-Milestone)
* [`nethash`](#Get-Blockchain-Nethash)
* [`reward`](#Get-Blockchain-Reward-Schedule)
* [`supply`](#Get-Total-Supply-of-ADAMANT-Tokens)

### Endpoint Format
```
GET /api/blocks/getStatus
```

### Example
```
GET http://endless.adamant.im/api/blocks/getStatus
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047435,
    "broadhash": "4a28272c915f74d118120bb47db547a18a7512e1d48092c48be86939a6d45b89",
    "epoch": "2017-09-02T17:00:00.000Z",
    "height": 10145334,
    "fee": 50000000,
    "milestone": 1,
    "nethash": "bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64",
    "reward": 45000000,
    "supply": 10198040075000000
}
```

## Get Node information

### Description
Full available informastion of ADAMANT node can be obtained with help of *GET* request to endpoint *node/status*. The successs response will be presented in such way:

* [`network:`](#Get-network-status-of-ADAMANT-Blockchain) 
 
   {
     * `broadhash`
     * `epoch`
     * `height`
     * `fee`
     * `milestone`
     * `nethash`
     * `reward`
     * `supply`
   
   }

* [`version:`](#Get-Node-Version)
   
   {
     * `version`
     * `build`
     * `commit`
   
   }
* `wsClient:`
   
   {
     * `enabled`
     * `port`
  
   }

### Endpoint Format
```
GET /api/node/status
```

### Example
```
GET https://endless.adamant.im/api/node/status
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58640735,
    "network": {
        "broadhash": "56327efc1c370dd3b1188e88a881d560e4822b2195a04b302afb87ed0d261bac",
        "epoch": "2017-09-02T17:00:00.000Z",
        "height": 10262516,
        "fee": 50000000,
        "milestone": 1,
        "nethash": "bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64",
        "reward": 45000000,
        "supply": 10203313265000000
    },
    "version": {
        "build": "",
        "commit": "b07aaf9580dffb5cc95cc65f303f6f1e5fca7d9c",
        "version": "0.5.2"
    },
    "wsClient": {
        "enabled": true,
        "port": 36668
    }
}
```

## Get Blockchain Fees Schedule	

### Description
In case you need to know all determined fees in ADAMANT blockchain you may request to endpoint *blocks/getFees* with *GET* method. In success response you'll get:

* `send` — 
* `vote` — fee for voting for delegate
* `delegate` — fee for registration ADAMANT account as a delegate at ADAMANT's delegete system
* `old_chat_message` — 
* `chat_message` — 
* `state_store` — 
* `profile_update` — 
* `avatar_upload` — 

### Endpoint Format
```
GET /api/blocks/getFees
```

### Example
```
GET http://endless.adamant.im/api/blocks/getFees
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58046908,
    "fees": {
        "send": 50000000,
        "vote": 5000000000,
        "delegate": 300000000000,
        "old_chat_message": 500000,
        "chat_message": 100000,
        "state_store": 100000,
        "profile_update": 5000000,
        "avatar_upload": 10000000
    }
}
```

***
# Transactions

Contains endpoints usefull to interact with transactions of ADAMANT blockchain.

## Get List of Transactions	

### Description
To get list of transacion.

Transacion presented by:
* `id` — id of transacion
* `height` — block height where transaction forged
* `blockId` — block id where transaction forged
* `type` — type of transaction
* `timestamp` —  transaction timestamp. Nodes do not accept transactions stamped in future
* `senderPublicKey` — public key of sender
* `senderId` —  ADAMANT address of sender
* `recipientId` — ADAMANT address of recepient. Default is null. Mandatory for chats and transfers (0,8).
* `recipientPublicKey` — public key of recepient
* `amount` — amount to transfer. For non-transfer transactions must be 0.
* `fee` — fee for operation. Depends on type of transaction
* `signature` — transaction signature

***
**NOTE** Read more about transacion structure on [AIP 10: General transaction structure for API calls](#https://aips.adamant.im/AIPS/aip-10)

***

### Endpoint Format
```
GET /api/transactions
```

### Example
```
GET http://endless.adamant.im/api/transactions
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58053292,
    "transactions": [{
        "id": "11264366001074550121",
        "height": 561543,
        "blockId": "3429158289885484258",
        "type": 8,
        "timestamp": 9637477,
        "senderPublicKey": "e7ae4e65030e6c8a2ab0202cef44505e745d6a94188dddacce90cdf856ffe793",
        "senderId": "U739223418543140447",
        "recipientId": "U3940220104803358724",
        "recipientPublicKey": "6553dcbf93e49c3c9c884a2ad4a7c05ded457d7ea6849778e36d41bd8fd8692e",
        "amount": 0,
        "fee": 500000,
        "signature": "17e464997cb06b4f85003d3be56b8075ed1cc7dd2f1896a6ce5212d58f8f038cd83ef556609ed1cd35af8c9f3e96f958c89cce5f7b3ad9d2f16dd7132cf2320f",
        "signatures": [],
        "confirmations": 9584962,
        "asset": {}
    }, {
        "id": "12326120508964052977",
        "height": 561543,
        "blockId": "3429158289885484258",
        "type": 8,
        "timestamp": 9637485,
        "senderPublicKey": "e7ae4e65030e6c8a2ab0202cef44505e745d6a94188dddacce90cdf856ffe793",
        "senderId": "U739223418543140447",
        "recipientId": "U3940220104803358724",
        "recipientPublicKey": "6553dcbf93e49c3c9c884a2ad4a7c05ded457d7ea6849778e36d41bd8fd8692e",
        "amount": 0,
        "fee": 500000,
        "signature": "19c18c35323a3c479008ecd019bd7f6d73b2aefb654a5be1c23e81b60c7e285e84b808254296826a0a57758c09354b08fc09bf996c2316372e314d7363b2c90a",
        "signatures": [],
        "confirmations": 9584962,
        "asset": {}
    },...]
}
```

## Get Transaction

### Description
To get transacion's *by id*.

### Endpoint Format
```
GET api/transactions/get?id={id}
```

### Example
```
GET http://endless.adamant.im/api/transactions/get?id=12154642911137703318
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58053524,
    "transaction": {
        "id": "12154642911137703318",
        "height": 3245671,
        "blockId": "13885000778367150465",
        "type": 8,
        "timestamp": 23284514,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U12777528161244463452",
        "recipientPublicKey": "738a15db24bd055d65a449dee27508708a2c6b8457c3033fb5f389ac0e3b4c9e",
        "amount": 0,
        "fee": 100000,
        "signature": "8c846fbd41b84635283096bb5833745886760776a433bb050505aaf045efb0f97ce69cd9f108dc4e58392bb507848e1e75d6ea203e7c7904881c44d0f61e2901",
        "signatures": [],
        "confirmations": 6900880,
        "asset": {}
    }
}
```

## Register Transaction

### Description
To register created transacionin ADAMANT blockchaine.

### Endpoint Format
```
POST /api/transactions/process

body {"transaction":"created transaction"}
```

### Example
```
POST http://endless.adamant.im/api/transactions/get?id=12154642911137703318
```

body
```
{
"transaction": {
        "id": "5738662183517760803",
        "height": 6318219,
        "blockId": "8129239473038365848",
        "type": 0,
        "timestamp": 38796752,
        "senderPublicKey": "d5c917f41b6ed556c24f4395ddf553596b48cc8f6ef87e0a71ab787473011ea0",
        "senderId": "U10666556853857590034",
        "recipientId": "U1712900685758064077",
        "recipientPublicKey": "18d20f84222efd56fadf6293a30a7f83ed1645d8e7a8bdc0ae14cffe02b222f3",
        "amount": 100000000,
        "fee": 50000000,
        "signature": "476dde1fd809e25459ecb91aace505bcc6d6a9c0f0b0a33e45f71b074bbb23df01ed774c8e012894c2ac42293f8136548c4ec8f732aed7e5c576cb9050338103",
        "signatures": [],
        "confirmations": 3864990,
        "asset": {}
    }
}
```

### Answer example
```
{
 success: true,
 nodeTimestamp: 38796752,
 transactionId: `5738662183517760803`
}
```
## Get Specific Unconfirmed Transaction

### Description
To get unconfirmed transaction *by id*.

### Endpoint Format
```
GET /api/transactions/queued/get?id={id}
```

### Example
```
GET http://endless.adamant.im/api/transactions/get?id=12154642911137703318
```

### Answer example
```
{
    "success": false,
    "nodeTimestamp": 58053631,
    "error": "Transaction not found"
}
```

## Get Specific Unconfirmed Transactions	

### Description
To get all unconfirmed transactions.

### Endpoint Format
```
GET /api/transactions/unconfirmed
```

### Example
```
GET http://endless.adamant.im/api/transactions/unconfirmed
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58053713,
    "transactions": [],
    "count": 0
}
```

***
# States

/////////////////////////////////////////////////////

## Get States by id 	

### Description
To get [states](#https://aips.adamant.im/AIPS/aip-3) of transactions.

### Endpoint Format
```
GET /api/states/get?id={}
```

### Example
```
GET http://endless.adamant.im/api/states/get?id=1
```

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58235046,
    "transactions": [{
        "id": "10000732883313796652",
        "height": 8996592,
        "blockId": "15189131937583810572",
        "type": 9,
        "timestamp": 52282069,
        "senderPublicKey": "d1235b2a443801af4ee8b95d8b02d3fc706020250903ac69b973de7ec7c628c5",
        "requesterPublicKey": null,
        "senderId": "U2276335094778207396",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "8db4b6379ea0b1de3ac19642d84c896b95c1c7cb1aa40b8fecfbbb7f007546d542b23cbdee7d30c5bd2c359711eda2b8c8d0c1db9c7ceb641aa1954e64859503",
        "signSignature": null,
        "signatures": [],
        "confirmations": null,
        "asset": {
            "state": {
                "value": "0x711e9d3aa5c8d7a157914be15e86ce4287bb19d3",
                "key": "eth:address",
                "type": 0
            }
        }
    }, {
        "id": "1000124719560163042",
        "height": 7036589,
        "blockId": "3011209184552940503",
        "type": 9,
        "timestamp": 42414373,
        "senderPublicKey": "633a63c3a34578a41a30b3074950121cd3befc5f3a13bc4beb7d9e950e30061c",
        "requesterPublicKey": null,
        "senderId": "U3461022864428928223",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "28c8533a600d091cb612e5f90ddd8ef559ee551a6f59e347fa7ac35be976d8e8db5cc0e93961963e357f3b945e1c0bf72579a0de8eaf851f4aca260d6ec8aa01",
        "signSignature": null,
        "signatures": [],
        "confirmations": null,
        "asset": {
            "state": {
                "value": "0x07d24792657f2C8dA34274b784a677abaCb939aB",
                "key": "eth:address",
                "type": 0
            }
        }
    },...]
}
```

***
# Chats

List of endpoints intended to work with chats and chatrooms in ADAMANT blockchain. 

## Chat list 	

### Description
....

### Endpoint Format
```
GET /api/chatrooms...
```

### Example
```
GET http://endless.adamant.im/api/chatrooms ??????????????/
POST
```

### Answer example
```
{
   
}
```
