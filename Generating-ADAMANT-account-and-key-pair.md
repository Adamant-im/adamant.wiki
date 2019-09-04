
1. A random Seed is being generated
1. The system produce a unique Passphrase based on this Seed value
1. The Passphrase is used to generate a Public and a Private keys
1. A user’s ADM Wallet Address is generated from the Public key




/**
 * Creates a hash based on a passphrase.
 * @param {string} passPhrase
 * @return {string} hash
 */
adamant.createPassphraseHash = function (passphrase) {
  const seedHex = bip39.mnemonicToSeedSync(passphrase).toString('hex')
  return crypto.createHash('sha256').update(seedHex, 'hex').digest()
}



/**
 * Creates a keypar based on a hash.
 * @implements {sodium}
 * @param {hash} hash
 * @return {Object} publicKey, privateKey
 */
adamant.makeKeypair = function (hash) {
  var keypair = sodium.crypto_sign_seed_keypair(hash)

  return {
    publicKey: keypair.publicKey,
    privateKey: keypair.secretKey
  }
}

/**
 * Calculates ADM address based on the public key specified
 * @param {any} publicKey public key to derive ADM address from
 * @returns {string}
 */
adamant.getAddressFromPublicKey = function (publicKey) {
  const publicKeyHash = crypto.createHash('sha256').update(publicKey, 'hex').digest()
  const temp = Buffer.alloc(8)

  for (var i = 0; i < 8; i++) {
    temp[i] = publicKeyHash[7 - i]
  }

  return 'U' + bignum.fromBuffer(temp).toString()
}


