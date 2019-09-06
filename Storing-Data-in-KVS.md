Accoding to ADAMANT'S API specifications all transactions with `type = 9` interpret as sroting data transactions and must contain `asset` type `state` with such fields as:

* `key` — key (type) of data at KVS
* `value` — data
* `type` — type of behavior

**NOTE** Read more about ADAMANT KVS at [AIP 3: Storing data in chain (KVS)](https://aips.adamant.im/AIPS/aip-3)

Related information:

* [What is ‘Key-Value Store’ in ADAMANT and How is it used to Store Contact Names?](https://medium.com/adamant-im/what-is-key-value-store-in-adamant-and-how-is-it-used-to-store-contact-names-4ee5f82ab77f)
* [AIP 3: Storing data in chain (KVS)](https://aips.adamant.im/AIPS/aip-3)

***

To get transactions with KVS you may send *GET* request to endpoint `/api/states/get`. 

To get transactions by specified key you need to send *GET* request to endpoint `/api/states/get` with pointing (one or several) `key` of KVS as a parameter.

***
**NOTE** Read more about parameters and filters of transactions at page [Transactions Query Language](https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language)

***

**[Keys of KVS at ADAMANT Blockchain](#Keys-of-KVS-at-ADAMANT-Blockchain)**

* [Storing other wallet address](#Storing-other-wallet-address)
* [Storing contact list](#Storing-contact-list)

**[Types of behavior of KVS](#Types-of-behavior-of-KVS)**

***

# Keys of KVS at ADAMANT Blockchain

## Storing other wallet address

This type of `key` helps to find ID of wallets of other coins saved at ADAMANT blockchain and linked with ADAMANT account. 

For universal using ADAMANT key's types present at format: `<name of coin>`+`":address"`.

Available key types:

* `eth:address` — Etherium wallet address (ETH and ERC-20)
* `lsk:address` — Lisk wallet address (LSK)
* `dash:address` — Dash wallet address (DASH)
* `doge:address` — Doge wallet address (DOGE)
* `btc:address` — Bitcoin wallet address (BTC) 

## Storing contact list

Key type `contact_list` intended to make ADAMANT apps more useful and comfortable for typical user. 

***
**NOTE** Get information about ADAMANT contact list at [AIP 7: Contacts List](https://aips.adamant.im/AIPS/aip-7)

***

### Saving nicknames

At ADAMANT KVS users can give nicknames to the ADAMANT accounts they chat with. At such case ADAMANT messanger create or upload transaction `type = 9` with `asset` = `state` and parameters:
`key` — `contact_list`
`value` — JSON-object with list of data at format: {`ADAMANT address`:`displayName`:{`nickname`}}
`type` — 0 (at ADAMANT blockchain)

**Example**

```
	{
        "id": "10014800688921633286",
        "height": 3934082,
        "blockId": "8667931668085608180",
        "type": 9,
        "timestamp": 26767443,
        "senderPublicKey": "84c3a150108b46dce0f1c7502f5f6bbac59d5f000b2a69ffcca3a8909f56bec3",
        "requesterPublicKey": null,
        "senderId": "U10561615679107418002",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "154fc023010628ea5d4c55a9bbc6973924b456863345e4f38b6f4bf83e5eb9ce518045c57e78a4d4e44c20ead7c5adce20fc43d13fe55b3cdb2a483175cd6507",
        "signSignature": null,
        "signatures": [],
        "confirmations": null,
        "asset": {
            "state": {
                "value": "
                	{\"U7047165086065693428\":
                		{\"displayName\":\"ADAMANT ICO\"},
                	 \"U15423595369615486571\":
                	 	{\"displayName\":\"ADAMANT Bounty Wallet\"},
                	 \"U8782236344013228528\":
                	 	{\"displayName\":\"\"}
                	}",
                "key": "contact_list",
                "type": 0
            }
        }
    }
  ```

### Saving confidation information 

Key `contact_list` also suits to save some other (different) information. At this way such information must be encrepted and presents at field `value` at format: 

* `message` — encrypted data
* `nonce` — encrypted nonce

**Example**

```
	{
		"id": "1001463241889403771",
        "height": 5175408,
        "blockId": "1809381931074917400",
        "type": 9,
        "timestamp": 33051046,
        "senderPublicKey": "838dd3ff3c020dc06bca9cbfb87f483eb1718e08683df51c48e59debf3e086a4",
        "requesterPublicKey": null,
        "senderId": "U18185489329856548906",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 100000,
        "signature": "60db5e42203ae13331fa76534a232c87dc6d9fe5d1fd2a84ecaa9659ad8377bff2a1027e789063c092243b902dc1af866b0c48fa6260a6b83382cf9ed6f20604",
        "signSignature": null,
        "signatures": [],
        "confirmations": null,
        "asset": {
            "state": {
                "value": "
                	{
                		\"nonce\":\"e867d4e2157cdefc6d8aba3cae871562600e04faec4b05d8\",
                		\"message\":\"1945578ec9faec4f655a580667bfea9d4110d9d594c76435941c8e0e97c2281105ff6a18dad959b6dd0fd8c423f15cf50b369ef2064301c97cf7567202ae142340b64d97b834175ee8e2c8f2a96f09530621cf80566c7be5b59d\"
                	}",
                "key": "contact_list",
                "type": 0
            }
        }
    }
  ```

# Types of behavior of KVS

By ADAMANT KVS specification `asset` type `state` can contain two types of saving information: full saving (`type = 0`) and updated data (`type = 1`)

*** 
**NOTE** Read more about saving types at [AIP 11: Behavior for KVS data](https://aips.adamant.im/AIPS/aip-11) 

***

