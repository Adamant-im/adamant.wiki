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
To get all bloks of ADAMANT chein.
Block consists of: id, version, timestamp, height, previousBlock, numberOfTransactions, totalAmount, totalFee, reward, payloadLength, payloadHash, generatorPublicKey, generatorId, blockSignature, confirmations, totalForged.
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