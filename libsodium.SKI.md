# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).SKI

## Module declaration
```realbasic
 Protected Module SKI
```

## Remarks

Contains all methods, properties, classes, etc. relating to secret key cryptography (SKI).

### Primitives
Operations in this module employ the following cryptographic primitives:
* Encryption: [XSalsa20](https://en.wikipedia.org/wiki/Salsa20)
* Message authentication: [Poly1305](https://en.wikipedia.org/wiki/Poly1305)

## Classes
* [KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)
* [SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)
* [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream)

## Methods

* [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.DecryptData)
* [EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.EncryptData)
* [GenerateMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.GenerateMAC)
* [VerifyMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.VerifyMAC)
