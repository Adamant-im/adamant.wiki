Accoding to ADAMANT'S API specifications all transactions with `type = 8` interpret as chat messages and must contain `asset` type `chat` with such fields as:

* `message` — encrypted message (string)
* `own_message` — ???? (string)
* `type` — type of message (integer)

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

### Example of transaction with decrypted message:

```
	{
        "id": "9175562912139726777",
        "height": 10288885,
        "blockId": "10475460465898092643",
        "type": 8,
        "timestamp": 58773228,
        "senderPublicKey": "2ac5eef60303003c90f662d89e60570d8661c8ba569e667296f5c7c97a0413ee",
        "requesterPublicKey": null,
        "senderId": "U8916295525136600565",
        "recipientId": "U2707535059340134112",
        "recipientPublicKey": "5a3c1da429ae925422892e69dc4f0ab6d7ac00cef229d2d992242dcfeca27b91",
        "amount": 0,
        "fee": 100000,
        "signature": "287dc2554025d8074d674d50ec785d530588e2b828f2d3f29687a4f05c8afc623e185896abc739ea2af8db199ec6e31c57426937343ff5ec154341cee8f72f0a",
        "signSignature": null,
        "signatures": [],
        "confirmations": null,
        "asset": {
            "chat": {
                "message": "9ae819297240f00bdc3627133c2e41efd27b022fcd0d011dfdda0941ba08399697f3e3bb5c46a43aff714ae1bac616b84617ce446d808523a14f278e5d88909837848e7aa69d9d4f9a95baae56df6ad4c274248d3d01a2cfccae51367dfab265a055d5ce991af654ee418839f94885876638863d172226b0369cd488c5727e6b1a42ba46fed014c1bf586dd2cab3afe7f10cb54864c099a680d5963778c9c4052df305497edc43082a7d60193650c331c6db9c9d9c0c8bbc004e53ac56586331453164b984c57a495810d709c9b984e4f367888d8a8ce1b26f528c1abdec08747e",
                "own_message": "6802a9e744aa3ba570d7e48fce5fe0f49184d0ce38ea40f7",
                "type": 1
            }
   		}
   	}
```

## Rich Content Messages

**[AIP 5: Rich Content Messages](https://aips.adamant.im/AIPS/aip-5)** 

**Message type**= 2

Type of messages contains information about transfers at currency other of ADM. In this way field `message` at `asset` `chat` will be presented by JSON-object with mandatory field `type`. At ADAMANT blockchain such object consists of:

* `comments` — encrypted message from comment's field at ADAMANT's messenger apps.
* `hash` — 
* `amount` — count of transfer
* `type` — type of transfer (mandatory) 

### Transfer types at ADAMANT blockchain

For universal using ADAMANT transfer's type presents at format: `<name of coin>`+`"_transaction"`.

Available transfer types:

* `eth_transaction` — Etherium coin (ETH)
* `lsk_transaction` — Lisk coin (LSK)
* `bz_transaction` — Bit-Z coin (BZ)
* `kcs_transaction` — KuCoin coin (KCS)
* `dash_transaction` — Dash coin (DASH)
* `bnb_transaction` — Binance coin (BNB)
* `doge_transaction` — Doge coin (DOGE)
* `btc_transaction` — Bitcoin (BTC)

***
**NOTE** Transfer of ADM throught the ADAMANT's messenger apps will have `type = 1` message with count of transfer at *transaction's* field `amount`

***  

### Example of transaction with decrypted message:

```

```

## Signal Messages

**[AIP 6: Signal Messages](https://aips.adamant.im/AIPS/aip-6)** 

**Message type**= 3

This type of message intended to sent some service information for chats and chatrooms. At ADAMANT's messenger apps such messages wont be shown as a chat's message, but will be interpret as f.e. signal message at push notification at iOS.  

### Example of transaction with decrypted message:

```

```