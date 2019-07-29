To separate transactions by their purpose you can use types of transactions (field `type` at objet `transaction`). At ADAMANT blockchain using 7 variants of type:

* [`0` — similar transaction for sending tokens](#Type-`0`:-Sending-tokens)
* [`1` —  is for second signature](#Type-`1`:-Second-signature) !!!!
* [`2` —  delegate registration](#Type-`1`:-Delegate-registration)
* [`3` —  voting for delegate at ADAMANT's delegate system](#Type-`1`:-Voting)
* [`4` —  is for multisignature](#Type-`1`:-Multisignature) !!!!
* [`8` —  sending messages (including Rich content) and In-Chat token transfers](#Type-`1`:-Sending-messages)
* [`9` —  storing data (KVS)](#Type-`1`:-Storing-data)

To interact with transactions you may use [endpont `/ap/transactions`](https://github.com/Adamant-im/adamant/wiki/API-Specification#Transactions) 

***
**NOTE** Read more about ADAMANT's transaction structure at [AIP 10: General transaction structure for API calls](https://aips.adamant.im/AIPS/aip-10)

***

## Type `0`: Sending tokens

Such transaction discribes transafer of ADM token between ADAMANT's accounts at blockchain. At this way field `asset` will be empty.

### Example of transaction:

```
	{
        "id": "18403419073955198807",
        "height": 3246897,
        "blockId": "1696318970118109075",
        "type": 0,
        "timestamp": 23290649,
        "senderPublicKey": "cdab95b082b9774bd975677c868261618c7ce7bea97d02e0f56d483e30c077b6",
        "senderId": "U15423595369615486571",
        "recipientId": "U3589996151080018161",
        "recipientPublicKey": "8932a618c01337a02bfd6786aca1daa355e0e6540372596fdef7ccf8b5b948c8",
        "amount": 9000000,
        "fee": 50000000,
        "signature": "c325f8c9d727f42b37451c80d247a3306cfa79f49eb4beae18c5e5ab11be29dc4a137959522b363bf82a5fb0bb91c96001be41ec465a5b68295fe184b673100d",
        "signatures": [],
        "confirmations": 7258092,
        "asset": {}
    }
``` 

## Type `1`: Second signature

/////

### Example of transaction:

```
	{
        "id": "3910824663512452535",
        "height": 8356626,
        "blockId": "3681894086339678180",
        "type": 1,
        "timestamp": 49055843,
        "senderPublicKey": "973dd1c620d4c21afa43b1611d32b9a5ab242b548993f8eeff7ff850252a6647",
        "senderId": "U5657332020691959008",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 500000000,
        "signature": "922c85513cda78c5d9dd8b990309db5b9a8c023d80b930eb52a6132e035124c2898d6aefefc0b295582b12bc5c0f13e5ce14844edb2f5e9ed97c05d854f6b20d",
        "signatures": [],
        "confirmations": 2148399,
        "asset": {}
    }
```

## Type `2`: Delegate registration

Type of transaction whith helps to indicate ADAMANT accounts signed as delegats at delegat's system of ADAMANT. This transactions will have such spicified field's value as:

* `recipientId` = NULL
* `recipientPublicKey` = NULL
* `amount` = 0
* `fee` = 300000000000 (fee for registration at ADAMANT delegate system))
* `asset` = NONE

### Example of transaction:

```
	{
        "id": "9970337616987571803",
        "height": 9130911,
        "blockId": "2640582970042287242",
        "type": 2,
        "timestamp": 52956148,
        "senderPublicKey": "6b99151b0e79146a40ab7f6f065e9e2f354fe1e64af8bc35bfa7f5fa5f510ee3",
        "senderId": "U2850997466368415658",
        "recipientId": null,
        "recipientPublicKey": null,
        "amount": 0,
        "fee": 300000000000,
        "signature": "07180f9934394af1223f607dffb6d4a27229ecadbef5dd1a8bc32f27f8778915ecbe1af052b8bb4e38dc1fb8d62207956e257ad63ec10cd590f4f1ca6f12720a",
        "signatures": [],
        "confirmations": 1373678,
        "asset": {}
    }
```   

## Type `3`: Voting

Transactions of this type intended to discribe voting activity of ADAMANT account. Specificity of such transactions is that `recipientId` and `senderId` (`senderPublicKey` and `recipientPublicKey`) contains same ADAMANT address (public key). Other spicified field's values are:

* `amount` = 0
* `fee` = 5000000000 (fee for voting at ADAMANT delegate system)
* `asset` = NONE

### Example of transaction:

```
	{
        "id": "9888167852341777698",
        "height": 10488572,
        "blockId": "16481510969712463150",
        "type": 3,
        "timestamp": 59782601,
        "senderPublicKey": "9560562121cdc41112a0b288101079346d9c67f5bbff1f4d5a29483258c9477a",
        "senderId": "U9221911598904803004",
        "recipientId": "U9221911598904803004",
        "recipientPublicKey": "9560562121cdc41112a0b288101079346d9c67f5bbff1f4d5a29483258c9477a",
        "amount": 0,
        "fee": 5000000000,
        "signature": "fe199a4a5790186c1c482c6f5c0de5b7baa0a66e4b97abcb96f47e197880ea8333dc57e1b497e32eabdb157ac834dbd85d58d7c550e8aabe208af79026279c04",
        "signatures": [],
        "confirmations": 16153,
        "asset": {}
    }
```   

## Type `4`: Multisignature

////////

## Type `8`: Sending messages

Transactions of such type contains at `asset` fielt JSON-objet type `chat` with encripted message inside.

***
**NOTE** Get more information about messages at ADAMANT blockchain at [Messages Types page](https://github.com/Adamant-im/adamant/wiki/Messages-Types)

***

### Example of transaction:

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

## Type `9`: Storing data

Transactions of such type contains at `asset` fielt JSON-objet type `key` with encripted information inside (ADAMANT KVS).

***
**NOTE** Get more information about key value storing at [Storing Data in KVS](https://github.com/Adamant-im/adamant/wiki/Storing-Data-in-KVS)

***

### Example of transaction:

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



