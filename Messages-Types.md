Chat is essential ADAMANT [transaction type](https://github.com/Adamant-im/adamant/wiki/Transactions-Types). 

Chats can be fetched using Chatrooms or Chat transactions. Chatrooms is a convenient endpoint for building messenger app, while Chat transaction is useful for creating bots.

Read more about Chatrooms in [AIP 14: Chatrooms API](https://aips.adamant.im/AIPS/aip-14).

# Chat Transactions

Chat [transaction](https://github.com/Adamant-im/adamant/wiki/API-Specification#Get-List-of-Transactions) is of type `8` and 
contains `asset` field with `chat` object:

* `message` — [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) message
* `own_message` — nonce
* `type` — type of chat message

Chat transaction example:

```
{
    "transaction": {
        "type": 8,
        "amount": 0,
        "senderId": "U12499126640447739963",
        "senderPublicKey": "e9cafb1e7b403c4cf247c94f73ee4cada367fcc130cb3888219a0ba0633230b6",
        "asset": {
            "chat": {
                "message": "cb682accceef92d7cddaaddb787d1184ab5428",
                "own_message": "e7d8f90ddf7d70efe359c3e4ecfb5ed3802297b248eacbd6",
                "type": 1
            }
        },
        "recipientId": "U15677078342684640219",
        "timestamp": 63228087,
        "signature": "c998be1c44e49be24cbcad71ee5cd4394832302086da259fa819bc38fc29ffe11094ab2b0e9ff301612f52cf5528e1fa9467fc26e6c26ace0f6f1dd39e4df20f"
    }
}
```

# Messages Types

* [Basic Encrypted Messages](#Basic-Encrypted-Messages)
* [Rich Content Messages](#Rich-Content-Messages)
  * [Crypto Transfer Messages](#Crypto-Transfer-Messages)
* [Signal Messages](#Signal-Messages)

## Basic Encrypted Messages

Basic Encrypted Message is a simple [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages)  message transaction which includes `message` and `own_message`. Type of message is `1`. 

Along with sending a message, Basic Encrypted Message can be used to transfer ADM tokens. Add integer `amount` of 1/10^8 ADM tokens (1 ADM = 100000000) in transaction object to make a token transfer. In this case `message` field will be used as a comment for ADM transfer. 

Note, transaction fee for Basic Encrypted Message with token trasfer is the same as for [Token Transfer Transactions type 0](https://github.com/Adamant-im/adamant/wiki/Transactions-Types), 0.5 ADM.

For additional information refer to [AIP 4: Basic Encrypted Messages](https://aips.adamant.im/AIPS/aip-4).

Example:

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

Rich Content Message is a special content message transaction that should be processed by client applications. Type of message is `2`.

Field `message` of Rich Content Message should contain [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) JSON of Rich Text:

```
{
    type: "RICH_MESSAGE_TYPE",
    text_fallback: "OPTIONAL_FALLBACK_FOR_CLIENTS_NOT_SUPPORTING_THIS_MESSAGE_TYPE"
}
```

Where `type` is string value, describing how to handle Rich Text. For example see [Crypto Transfer Messages](#Crypto-Transfer-Messages). Optional field `text_fallback` can be added to show explanation text on client apps that don’t support this `type`. Rich Text JSON may have any other fields, only `type` field is required.

For additional information refer to [AIP 5: Rich Content Messages](https://aips.adamant.im/AIPS/aip-5).

Example:

```
{
    "transaction": {
        "type": 8,
        "amount": 0,
        "senderId": "U15677078342684640219",
        "senderPublicKey": "e16e624fd0a5123294b448c21f30a07a0435533c693b146b14e66830e4e20404",
        "asset": {
            "chat": {
                "message": "70cbd07ff2ceaf0fc38a01ef9...",
                "own_message": "e98794eaedf47e...",
                "type": 2
            }
        },
        "recipientId": "U7972131227889954319",
        "timestamp": 46116887,
        "signature": "8fc2a54604109a6fcdccec2..."
    }
}
```

### Crypto Transfer Messages

Crypto Transfer Message is a kind of [Rich Content Message](#Rich-Content-Messages) designed for displaying In-Chat crypto transfers. Crypto Transfer Message refers to transferring non-ADM tranactions. ADM transfers are processed in other ways:

* For transferring ADM without comments, see [Token Transfer Transactions type 0](https://github.com/Adamant-im/adamant/wiki/Transactions-Types)
* For transferring ADM with a comment, see [Basic Encrypted Messages](#Basic-Encrypted-Messages) where `amount` > 0

General way of making In-Chat non-ADM transfer:

1 Send Crypto Transfer Message in ADM network
1 Send external token transaction in its own network
1 Watch for external token transaction in its own network and update its status. It is a client app responsibility to validate external token transactions.

Field `message` of Crypto Transfer Message should contain [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) JSON incuding:

* `type` — represents token’s network and looks like `<coin>_transaction`. Examples: `eth_transaction`, `lsk_transaction`, `dash_transaction`, `doge_transaction`, `btc_transaction`. Client apps should process `type` case insensetive, e.g., `ETH_transaction` = `eth_transaction`. Mandatory.
* `amount` — transferred value in tokens of its network. Decimal separator is `.`. String, mandatory.
* `comments` — optional, and may include comment for this transfer, shown to both recepient and sender.
* `hash` — transaction id in token’s network. Used to check transaction status. Mandatory.
* `text_fallback` can be added to show explanation text messages on client apps that doesn’t support specified type.

For additional information refer to [AIP 12: Non-ADM crypto transfer messages](https://aips.adamant.im/AIPS/aip-12).

Example of `message` object before encryption:

```
{
	type: "eth_transaction"
	text_fallback: "Ether transactions are not supported by application yet"
	amount: "0.002"
	comments: "I like to send it, send it"
	hash: "0xfa46d2b3c99878f1f9863fcbdb0bc27d220d7065c6528543cbb83ced84487deb"
}
```

## Signal Messages

Signal Message is a special message transaction that should be hidden by client applications, but processed by services (f. e. registarion on Push Notification service). Type of message is `3`.

Signal Messages must be [encrypted](https://github.com/Adamant-im/adamant/wiki/Encrypting-and-Decrypting-Messages) same way as [Basic Encrypted Messages](#Basic-Encrypted-Messages).

For additional information refer to [AIP 6: Signal Messages](https://aips.adamant.im/AIPS/aip-6).

# Sending and fetching messages

To fetch messages from ADAMANT blockcahin, use [Chats and Chatrooms](https://github.com/Adamant-im/adamant/wiki/API-Specification#chats-and-chatrooms-1) endpoints.

To send a new message, use [`/api/chats/process`](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-chat-message-transaction) endpoint.
