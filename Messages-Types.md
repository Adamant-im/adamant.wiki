Accoding to ADAMANT'S API specifications all transactions with `type=8` interpret as chat messages and must contain `asset` type `chat` with such fields as:

* `message` — encrypted message
* `own_message` — 
* `type` — type of message

To get messages of all types you may send *GET* request to endpoint `/api/chats/get`. 

To get messages by specified type you need to send *GET* request to endpoint `/api/chats/get` with pointed (one or several) `type` of message as a parameter.

***
**NOTE** Read more about parameters and filters of chats at page [Transactions Query Language](https://github.com/Adamant-im/adamant/wiki/Transactions-Query-Language)

***

* [ Basic Encrypted Messages (message type=1)](#Basic-Encrypted-Messages)
* [ Rich Content Messages (message type=2)](#Rich-Content-Messages)
* [ Signal Messages (message type=3)](#Signal-Messages)

***

## Basic Encrypted Messages


**Message type = 1**

**[AIP 4: Basic Encrypted Messages](https://aips.adamant.im/AIPS/aip-4)** 

Presents basic encrypted message of chat 



## Rich Content Messages

## Signal Messages