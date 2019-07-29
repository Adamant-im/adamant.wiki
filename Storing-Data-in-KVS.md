Accoding to ADAMANT'S API specifications all transactions with `type = 9` interpret as sroting data transactions and must contain `asset` type `state` with such fields as:

* `key` — key (type) of data at KVS
* `value` — data
* `type` — type of behavior

***
**NOTE** Read more about ADAMANT KVS at [AIP 3: Storing data in chain (KVS)](https://aips.adamant.im/AIPS/aip-3)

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

* `eth:address` — Etherium wallet address (ETH)
* `lsk:address` — Lisk wallet address (LSK)
* `bz:address` — Bit-Z wallet address (BZ)
* `kcs:address` — Kuwallet address wallet address (KCS)
* `dash:address` — Dash wallet address (DASH)
* `bnb:address` — Binance wallet address (BNB)
* `doge:address` — Doge wallet address (DOGE)
* `btc:address` — Bitcoin wallet address (BTC) 

## Storing contact list

Key type `contact_list` intended to make ADAMANT apps more useful and comfortable for typical user. 

### Saving nicknames 


### Saving confidation information 

At ADAMANT blockchain `value` of KVS with such `key` contains data about 
"value": "{\"U7047165086065693428\":{\"displayName\":\"ADAMANT ICO\"},\"U15423595369615486571\":{\"displayName\":\"ADAMANT Bounty Wallet\"},\"U8782236344013228528\":{\"displayName\":\"\"}}",
                "key": "contact_list",

"value": "{\"nonce\":\"e867d4e2157cdefc6d8aba3cae871562600e04faec4b05d8\",\"message\":\"1945578ec9faec4f655a580667bfea9d4110d9d594c76435941c8e0e97c2281105ff6a18dad959b6dd0fd8c423f15cf50b369ef2064301c97cf7567202ae142340b64d97b834175ee8e2c8f2a96f09530621cf80566c7be5b59d\"}",
                \"nonce\":\"df04bc1754fef104b5386471f76ea74e3e68322f8f82205d\",\"message\":\"c738fd43878bac5020655259dcfe3a10fa1a086265566821b5e4468f4ec5ebfc6addbcd0594ab44d49d2896cf5cb7960ca4dc2f9644095586cd2ea57b3a7ab3188d585b3042010efee13282230994c575d24f946bf785d63f6d7a83fbddfe091c29ff6cc0bc3d2aaeeaae2ae1f48570d82ac7cfb1d40934671fe9ef5d9b5b14fe99733c69830e38897ccdd770041648c26c76f0cbba13a2ad2a06c3b62ed2cdff6553daa90e4b80be5b40e7102913698047b8f815f171a0da6f0fd916b2796552a5864bb3215effbaba4bcc99ceac6f85ab4e84a0adf6e9014d32822f8bffd16edda655d8568e167f2ce0f9e9e450ec89176f35f7624f449a9bec8194bdc444bdc4b1e1963faf5f685eb4ac3bc\"}",
                "