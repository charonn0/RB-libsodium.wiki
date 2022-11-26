# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).SecretKey

## Class Declaration
```realbasic
 Protected Class SecretKey
```

## Remarks
This class contains a secret key for use with symmetric key encryption and message authentication. Encryption, decryption, and MAC generation/validation use the same key, so it must be kept secret at all times.

To generate a brand new secret key use the [Generate()](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Generate) shared method. To derive a secret key from a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) use the [Constructor(Password)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Constructor) method. Derivation requires a random salt, which you should get from the [Password.RandomSalt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.RandomSalt) shared method.

Encryption/decryption needs a Nonce value to work. Use the [RandomNonce()](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.RandomNonce) shared method to generate securely random nonces.


## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Export)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Operator_Compare)
* [Salt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Salt)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Value)

## Shared methods
* [Generate](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Generate)
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Import)
* [RandomNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.RandomNonce)
