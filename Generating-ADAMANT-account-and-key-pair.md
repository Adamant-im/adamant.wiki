All transactions in ADAMANT blockchain are [signed](https://github.com/Adamant-im/adamant/wiki/Signing-Transactions) by their senders, [ADAMANT accounts](https://github.com/Adamant-im/adamant/wiki/API-Specification#Account-1) with publicKey and privateKey — a key pair, and can be validated with publicKey only.

# Key pair

A key pair consists of a private key and a public key. A private key is a string of numbers and letters only known to the owner of the key. The public key is derived from the private key and can be used to validate that the private key belongs to the owner without providing access to their private key. Elliptic curve cryptography is used to generate cryptographically secure key pairs.

The process used to generate the key pair operates in the following manner:

[[images/keypair.png]]

When a user creates an account, a [BIP39 mnemonics](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) (the passphrase) is generated for the user. This passphrase is hashed using the SHA-256 hash function into a 256-bit string. This hash is subsequently used as a seed in [Ed25519](https://ed25519.cr.yp.to/) to generate the private key _ks_ and derive its public key _kp_.

With this private key, the user is able to sign transactions into a transaction object and broadcast that object to the network. The public key is included as part of the transaction and the nodes that receive the transaction are able to verify the validity of the signature using _kp_. This provides effective security for both the user and the network since _ks_ is known only to the user and _kp_ can validate that the signature is valid.

# Generating ADAMANT accounts

ADAMANT accounts **must be generated locally** within the application, and then publicKey to be [broadcasted to ADAMANT network](https://github.com/Adamant-im/adamant/wiki/API-Specification#Create-new-account). Account generation scheme:

[[images/account_flow.png]]

## 1. A random Seed is being generated and a unique Passphrase based on this Seed value

ADAMANT passPhrase is a mnemonic phrase compatible with [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki).

Example: 

``` js
import Mnemonic from 'bitcore-mnemonic'
this.passphrase = new Mnemonic(Mnemonic.Words.ENGLISH).toString()
```

## 2. A keypair is generated using SHA-256 hash of passPharse

Example: 

``` js
import * as bip39 from 'bip39'
import crypto from 'crypto'

adamant.createPassphraseHash = function (passphrase) {
  const seedHex = bip39.mnemonicToSeedSync(passphrase).toString('hex')
  return crypto.createHash('sha256').update(seedHex, 'hex').digest()
}
```

``` js
import sodium from 'sodium-browserify-tweetnacl'

adamant.makeKeypair = function (hash) {
  var keypair = sodium.crypto_sign_seed_keypair(hash)
  return {
    publicKey: keypair.publicKey,
    privateKey: keypair.secretKey
  }
}
```

## 3. A user’s ADM Wallet Address is generated from the publicKey's SHA-256 hash

An ADAMANT address or the wallet ID is derived from the public key. The public key is hashed using SHA-256, at which point the first 8 bytes of the hash are reversed. The account ID is the numerical representation of those 8 bytes, with the leading ’U’ character. ADAMANT address is a part of [ADAMANT account](https://github.com/Adamant-im/adamant/wiki/API-Specification#Account-1).

Example: 

``` js
import crypto from 'crypto'

adamant.getAddressFromPublicKey = function (publicKey) {
  const publicKeyHash = crypto.createHash('sha256').update(publicKey, 'hex').digest()
  const temp = Buffer.alloc(8)
  for (var i = 0; i < 8; i++) {
    temp[i] = publicKeyHash[7 - i]
  }
  return 'U' + bignum.fromBuffer(temp).toString()
}
```
