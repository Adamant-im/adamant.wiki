Accoding to ADAMANT'S API specifications all transactions with `type = 9` interpret as sroting data transactions and must contain `asset` type `state` with such fields as:

* `key` — encrypted message
* `value` — ????
* `type` — type of message

To get transactions with KVS you may send *GET* request to endpoint `/api/states/get`. 

To get transactions by specified key you need to send *GET* request to endpoint `/api/states/get` with pointed (one or several) `key` of KVS as a parameter.

***
**NOTE** Read more about parameters and filters of chats at page [Transactions Query Language](https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language)

***

**Keys of KVS**

* [ Storing other wallet address](#Storing-other-wallet-address)
* [ Storing contact list](#Storing-contact-list)

## Storing other wallet address




## Storing contact list
