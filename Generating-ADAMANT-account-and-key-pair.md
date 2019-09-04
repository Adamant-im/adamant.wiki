All transactions in ADAMANT blockchain are being signed with the use of a private key and robust
cryptosigning algorithm [Ed25519 EdDSA](https://ed25519.cr.yp.to/).

Transactions are signed with publicKey and privateKey of tx sender — a keypair, and can be validated with publicKey only. publicKey is vailable for everyone and represents a part of [ADAMANT account](https://github.com/Adamant-im/adamant/wiki/API-Specification#Account-1).

ADAMANT accounts **must be generated locally** within the application, and then publicKey to be [published on ADAMANT node](https://github.com/Adamant-im/adamant/wiki/API-Specification#Create-new-account). Account generation scheme:

[[images/account_flow.png]]

# 1. A random Seed is being generated and a unique Passphrase based on this Seed value

ADAMANT passPhrase is a mnemonic phrase compatible with [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki).

Example: 

``` js
import Mnemonic from 'bitcore-mnemonic'
this.passphrase = new Mnemonic(Mnemonic.Words.ENGLISH).toString()
```

# 2. A keypair is generated using SHA-256 hash of passPharse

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

# 3. A user’s ADM Wallet Address is generated from the publicKey's SHA-256 hash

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


