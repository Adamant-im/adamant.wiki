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