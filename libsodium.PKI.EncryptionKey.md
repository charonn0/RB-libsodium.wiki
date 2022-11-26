# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).EncryptionKey

## Class Declaration
```realbasic
 Protected Class EncryptionKey
```

## Remarks
This class contains a curve25519 key pair for use with authenticated public key encryption. 

To generate a brand new key pair use the [Generate](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Generate) shared method, optionally passing in some seed data. To derive a key pair from a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) use the [Constructor(Password)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Constructor) method.

To import and export the **secret** half of an encryption key use the [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Import) and [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Export) methods; use the [ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey) class to import or export the public half.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Export)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Operator_Compare)

## Shared methods
* [Derive](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Derive)
* [Generate](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Generate)
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Import)
* [RandomNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.RandomNonce)
* [RandomSeed](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.RandomSeed)

## See also
* [libsodium.PKI.DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.DecryptData) method
* [libsodium.PKI.EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptData) method
* [libsodium.PKI.SealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SealData) method
* [libsodium.PKI.UnsealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.UnsealData) method
* [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) class