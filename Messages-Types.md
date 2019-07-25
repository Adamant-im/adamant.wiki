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

**[AIP 4: Basic Encrypted Messages](https://aips.adamant.im/AIPS/aip-4)** 

**Message type**= 1

Presents basic [encrypted](#https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) message of chat. This type of messages interpret by ADAMANT's messenger app as simple chat's message. At this way information from field `message` [decrypted](#https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) and displayed in the corresponding chat.

## Rich Content Messages

**[AIP 5: Rich Content Messages](https://aips.adamant.im/AIPS/aip-5)** 

**Message type**= 2

Type of messages contain information about transfers at currency other of ADM. In this way field `message` at `asset` `chat` will be presented by JSON-object with mandatory field `type`. At ADAMANT blockchain such object consists of:

* `comments` — encrypted message from comment's field at ADAMANT's messenger apps.
* `hash` — 
* `amount` — count of transfer
* `type` — type of transfer (mandatory) 

Transfer types at ADAMANT blockchain:

* `eth_transaction` — Etherium coin (ETH)
* `lsk_transaction` — Lisk coin (LSK)
* `bz_transaction` — Bit-Z coin (BZ)
* `kcs_transaction` — KuCoin coin (KCS)
* `dash_transaction` — Dash coin (DASH)
* `bnb_transaction` — Binance coin (BNB)
* `doge_transaction` — Doge coin (DOGE)
* `btc_transaction` — Bitcoin (BTC)

***
**NOTE** Transfer of ADM throught the ADAMANT's messenger apps will have `type=1` message with count of transfer at *transaction's* field `amount`

***  

## Signal Messages

**[AIP 6: Signal Messages](https://aips.adamant.im/AIPS/aip-6)** 

**Message type**= 3

This type of message intended to sent some service information for chats and chatrooms. At ADAMANT's messenger apps such messages wont be shown as a chat's message, but will be interpret as f.e. signal message at push notification at iOS.  
