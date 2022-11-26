# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).SigningKey

## Class Declaration
```realbasic
 Protected Class SigningKey
```

## Remarks
This class contains a Ed25519 key pair for use with public key signatures. 

To generate a brand new key pair use the [Generate()](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Generate) shared method, optionally passing in some seed data. To derive a key pair from a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) use the [Constructor(Password)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Constructor) method.

To import and export the **secret** half of a signing key use the [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Import) and [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Export) methods; use the [ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey) class to import or export the public half.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Export)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Operator_Compare)
* [Seed](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Seed)

## Shared methods
* [Derive](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Derive)
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Import)
* [Generate](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Generate)
* [RandomSeed](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.RandomSeed)

## See also
* [libsodium.PKI.SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData) method
* [libsodium.PKI.VerifyData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.VerifyData) method
* [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) class