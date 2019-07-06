# Account

Interacting with ADAMANT accounts.

## Get Account Information from Address
### Description
To get *by ADAMANT address* such information as address, unconfirmedBalance, balance, publicKey, unconfirmedSignature, secondSignature, secondPublicKey, multisignatures, u_multisignatures.
### Endpoint Format
GET /api/accounts?address={address}

{address} - ADAMANT address
### Example
GET http://endless.adamant.im/api/accounts?address=U777355171330060015

### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58030181,
    "account": {
        "address": "U777355171330060015",
        "unconfirmedBalance": "4452583259677",
        "balance": "4452583259677",
        "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34",
        "unconfirmedSignature": 0,
        "secondSignature": 0,
        "secondPublicKey": null,
        "multisignatures": [],
        "u_multisignatures": []
    }
}
```
## Get Account Information
### Description
To get *by private key* such account information  as address, unconfirmedBalance, balance, publicKey, unconfirmedSignature, secondSignature, secondPublicKey, multisignatures, u_multisignatures.
### Endpoint Format
POST /api/accounts/open 

body:
{ "secret": "secret key of account" }
### Example
POST http://endless.adamant.im/api/accounts/open

body
{
"secret" : "shift credit run sea order flower tribe invest march govern blanket absorb"
}
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58042580,
    "account": {
        "address": "U17503614588421099901",
        "unconfirmedBalance": "9900000",
        "balance": "9900000",
        "publicKey": "d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b",
        "unconfirmedSignature": 0,
        "secondSignature": 0,
        "secondPublicKey": null,
        "multisignatures": null,
        "u_multisignatures": null
    }
}
```
## Get Account Balance
### Description
To get *by ADAMANT address* such information as balance and unconfirmedBalance  
### Endpoint Format
GET /api/accounts/getBalance?address={address}
{address} - ADAMANT address
### Example
GET http://endless.adamant.im/api/accounts/getBalance?address=U777355171330060015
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
To get *by ADAMANT address* such information as publicKey  
### Endpoint Format
GET /api/accounts/getPublicKey?address={address}
{address} - ADAMANT address
### Example
GET http://endless.adamant.im/api/accounts/getPublicKey?address=U777355171330060015
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58043820,
    "publicKey": "a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34"
}
```
## Generate Public Key
### Description
To generate and get *by private key* such information as publicKey  
### Endpoint Format
POST /api/accounts/generatePublicKey	
body:
{ 
"secret": "secret key of account" 
}
### Example
POST http://endless.adamant.im/api/accounts/generatePublicKey

body
{
"secret" : "shift credit run sea order flower tribe invest march govern blanket absorb"
}
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58044015,
    "publicKey": "d4934ceb46d7325c29df3723d3d7191387d417f43ecd3d235e7cda002161e98b"
}
```
## Get Vote Data Of An Account
### Description
To get *by ADAMANT address* list of delegates ADAMANT wallet votes for. 
### Endpoint Format
GET /api/accounts/delegates?address={address}
{address} - ADAMANT address
### Example
GET http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015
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
## Get Vote Data Of An Account
### Description
To get *by ADAMANT address* list of delegates ADAMANT wallet votes for. 
### Endpoint Format
GET /api/accounts/delegates?address={address}
{address} - ADAMANT address
### Example
GET http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015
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
# Blocks
## Get Blocks
### Description
To get all bloks of ADAMANT chain.

Block consists of: 
* id 
* version 
* timestamp 
* height 
* previousBlock
* numberOfTransactions 
* totalAmount 
* totalFee
* reward
* payloadLength
* payloadHash
* generatorPublicKey
* generatorId
* blockSignature
* confirmations
* totalForged
### Endpoint Format
GET /api/blocks
### Example
GET http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015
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
## Get Block by Id
### Description
To get *by id* block's information 
### Endpoint Format
GET /api/blocks/get?id={id}
{id} - block's id
### Example
GET http://endless.adamant.im/api/accounts/delegates?address=U777355171330060015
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
## Get Blockchain Fee
### Description
To get block's fee 
### Endpoint Format
GET /api/blocks/getFee
### Example
GET http://endless.adamant.im/api/blocks/getFee
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58046803,
    "fee": 50000000
}
```
## Get Blockchain Fees Schedule	
### Description
To get fees of ADAMANT chain 
### Endpoint Format
GET /api/blocks/getFees
### Example
GET http://endless.adamant.im/api/blocks/getFees
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58046908,
    "fees": {
        "send": 50000000,
        "vote": 5000000000,
        "secondsignature": 500000000,
        "delegate": 300000000000,
        "multisignature": 500000000,
        "dapp": 2500000000,
        "old_chat_message": 500000,
        "chat_message": 100000,
        "state_store": 100000,
        "profile_update": 5000000,
        "avatar_upload": 10000000
    }
}
```
## Get Blockchain Reward Schedule	
### Description
To get ADAMANT's chain reward 
### Endpoint Format
GET /api/blocks/getReward
### Example
GET http://endless.adamant.im/api/blocks/getReward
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
To get ADAMANT's chain supply 
### Endpoint Format
GET /api/blocks/getSupply
### Example
GET http://endless.adamant.im/api/blocks/getSupply
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047218,
    "supply": 10198038140000000
}
```
## Get Blockchain Height	
### Description
To get ADAMANT's chain height
### Endpoint Format
GET /api/blocks/getHeight
### Example
GET http://endless.adamant.im/api/blocks/getHeight
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047354,
    "height": 10145318
}
```
## Get Blockchain Nethash	
### Description
To get ADAMANT's blockchain nethash
### Endpoint Format
GET /api/blocks/getNethash
### Example
GET http://endless.adamant.im/api/blocks/getNethash
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047702,
    "nethash": "bd330166898377fb28743ceef5e43a5d9d0a3efd9b3451fb7bc53530bb0a6d64"
}
```
## Get Blockchain Milestone
### Description
To get ADAMANT's blockchain milestone
### Endpoint Format
GET /api/blocks/getMilestone
### Example
GET http://endless.adamant.im/api/blocks/getMilestone
### Answer example
```
{
    "success": true,
    "nodeTimestamp": 58047777,
    "milestone": 1
}
```
## Get Block's status	
### Description
To get such ADAMANT's blockchain information as broadhash, epoch, height, fee, milestone, nethash, reward, supply
### Endpoint Format
GET /api/blocks/getStatus
### Example
GET http://endless.adamant.im/api/blocks/getStatus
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
# Delegates
## Get Delegates	
### Description
To get list of delegates of ADAMANT's blockchain

Deleget's information presented by:
* username
* address
* publicKey
* vote
* votesWeight
* producedblocks
* missedblocks
* rate
* rank
* approval
* productivity 
### Endpoint Format
GET /api/delegates 
### Example
GET http://endless.adamant.im/api/delegates 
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
    },....
}
```
## Search for Delegates	
### Description
Search for ADAMANT's chain delegate by its full or part of username
### Endpoint Format
GET /api/delegates/search?q={searchCriteria}
### Example
GET http://endless.adamant.im/api/delegates/search?q=ly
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
To get delegates count of ADAMANT's chain 
### Endpoint Format
GET /api/delegates/count
### Example
GET http://endless.adamant.im/api/delegates/count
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
To get *by publicKey* shuch information about voters as username, address, publicKey, balance
### Endpoint Format
GET /api/delegates/voters?publicKey={publicKey}
### Example
GET /api/delegates/voters?publicKey=a9407418dafb3c8aeee28f3263fd55bae0f528a5697a9df0e77e6568b19dfe34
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

