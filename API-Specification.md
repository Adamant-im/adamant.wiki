# Account

Interacting with ADAMANT accounts.

## Get Account Information from Address
### Description
Give information in JSON-format such as address, unconfirmedBalance, balance, publicKey
### Endpoint Format
GET /api/accounts?address={address}

{address} - ADAMANT address
### Example
http://endless.adamant.im/api/accounts?address=U777355171330060015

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
