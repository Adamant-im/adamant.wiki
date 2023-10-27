All transactions in ADAMANT blockchain are being signed with robust cryptosigning algorithm [Ed25519 EdDSA](https://tools.ietf.org/html/rfc8032).

# ADAMANT Transaction

Transaction is represented by JSON object with fields indicating its parameters like sender, recipient and amount to transfer.

Every transaction, regardless of the [type](https://github.com/Adamant-im/adamant/wiki/Transaction-Types), must be signed by the sender prior to being accepted by the network. The process of signing the transaction is identical for every transaction. First, a data block representing the transaction must be generated. Each data block contains a specific set of standardized information. Additional information contained in the data block will differ depending on the type of the transaction.

The following fields must be present in all types of transactions:

- A 8 bit integer identifying the type of the transaction
- A 32 bit epoch timestamp of when the transaction has been created
- The 256 bit public key of the issuer of the transaction
- A 64 bit integer representing the amount of tokens to be transferred

The other fields will be added to this schema depending on the [transaction type](https://github.com/Adamant-im/adamant/wiki/Transaction-Types). Once the data block has been generated, it is hashed using the SHA-256 algorithm, and this hash is signed using the [key pair](https://github.com/Adamant-im/adamant/wiki/Generating-ADAMANT-account-and-key-pair) of the issuer. The transactionID is generated from the data block. In order to compute the transactionID the system takes the data block with the completed signature information and hashes this block using SHA-256 and the first 8 bytes of the hash are reversed and which is then used as the transactionID.

A signed transaction uses the following flow:

[[images/sign.png]]

Finally, a transaction signature must be included to transaction object before it's broadcasted to the network.

# Signing a transaction

A transaction **must be signed locally** in application and then broadcasted to the network.

Implementation example of transaction signing can be found in [ADAMANT Web Application](https://github.com/Adamant-im/adamant-im/blob/master/src/lib/adamant.js). Below are some parts of the code and explanation.

## 1. Generating transaction's data block

``` js
/**
 * Calls `getBytes` based on transaction type
 * @see privateTypes
 * @implements {ByteBuffer}
 * @param {transaction} trs
 * @param {boolean} skipSignature
 * @param {boolean} skipSecondSignature
 * @return {!Array} Contents as an ArrayBuffer.
 * @throws {error} If buffer fails.
 */

adamant.getBytes = function (transaction) {

  ...

  switch (transaction.type) {
    case constants.Transactions.SEND:
      break
    case constants.Transactions.CHAT_MESSAGE:
      assetBytes = this.chatGetBytes(transaction)
      assetSize = assetBytes.length
      break
    case constants.Transactions.STATE:
      assetBytes = this.stateGetBytes(transaction)
      assetSize = assetBytes.length
      break
    case constants.Transactions.DELEGATE:
      assetBytes = this.delegateGetBytes(transaction)
      assetSize = assetBytes.length
      break
    case constants.Transactions.VOTE:
      assetBytes = this.voteGetBytes(transaction)
      assetSize = assetBytes.length
      break
    default:
      alert('Not supported yet')
  }

  var bb = new ByteBuffer(1 + 4 + 32 + 8 + 8 + 64 + 64 + assetSize, true)

  bb.writeByte(transaction.type)
  bb.writeInt(transaction.timestamp)

  ...

  bb.flip()
  var arrayBuffer = new Uint8Array(bb.toArrayBuffer())
  var buffer = []

  for (var i = 0; i < arrayBuffer.length; i++) {
    buffer[i] = arrayBuffer[i]
  }

  return Buffer.from(buffer)
}

```

## 2. Calculating transaction's SHA-256 hash and ID

``` js
/**
 * Creates hash based on transaction bytes.
 * @implements {getBytes}
 * @implements {crypto.createHash}
 * @param {transaction} trs
 * @return {hash} sha256 crypto hash
 */
adamant.getHash = function (trs) {
  return crypto.createHash('sha256').update(this.getBytes(trs)).digest()
}

/**
 * Calculates transaction id based on transaction hash
 * @implements {bignum}
 * @implements {getHash}
 * @param {transaction} trs
 * @return {string} id
 */
Transaction.prototype.getId = function (trs) {
  var hash = this.getHash(trs);
  var temp = Buffer.alloc(8);
  for (var i = 0; i < 8; i++) {
    temp[i] = hash[7 - i];
  }

  var id = bignum.fromBuffer(temp).toString();
  return id;
};
```

## 3. Calculating transaction's signature

``` js

adamant.transactionSign = function (trs, keypair) {
  var hash = this.getHash(trs)
  return this.sign(hash, keypair).toString('hex')
}

/**
 * Creates a signature based on a hash and a keypair.
 * @implements {sodium}
 * @param {hash} hash
 * @param {keypair} keypair
 * @return {signature} signature
 */
adamant.sign = function (hash, keypair) {
  return sodium.crypto_sign_detached(hash, Buffer.from(keypair.privateKey, 'hex'))
}
```

# Broadcasting a transaction

When transaction is formed and signed, it can be broadcasted to the network using [POST endpoint](https://github.com/Adamant-im/adamant/wiki/API-Specification#register-transaction).

Put `Content-Type: application/json; charset=utf-8` in request header.
