# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).PKI

## Module declaration
```realbasic
 Protected Module PKI
```

## Remarks

Contains all methods, properties, classes, etc. relating to public key cryptography (PKI). 

### Primitives
Operations in this module employ the following cryptographic primitives:
* Key exchange: [X25519](https://en.wikipedia.org/wiki/Curve25519)
* Encryption: [XSalsa20](https://en.wikipedia.org/wiki/Salsa20)
* Signatures: [Ed25519](https://en.wikipedia.org/wiki/EdDSA)
* Message authentication: [Poly1305](https://en.wikipedia.org/wiki/Poly1305)

## Classes
* [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)
* [ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey)
* [KeyPair](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.KeyPair)
* [SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret)
* [SigningDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest)
* [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey)

## Methods

* [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.DecryptData)
* [EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptData)
* [SealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SealData)
* [SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData)
* [UnsealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.UnsealData)
* [VerifyData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.VerifyData)
