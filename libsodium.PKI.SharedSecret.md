# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).SharedSecret

## Class Declaration
```xojo
 Protected Class SharedSecret
```

## Remarks
This class contains a curve25519 shared key derived from one user's public key and the other user's private key using X25519, a state-of-the-art Elliptic Curve Diffie-Hellman (ECDH) function. This shared key is ordinarily re-computed every time a user encrypts or decrypts a message, so pre-computing it can be more efficient.

To derive a shared key pass the public key of one user and the private key of the other user to the [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Constructor) method.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Export)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Value)

## Shared methods
* [DeriveSharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.DeriveSharedSecret)
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Import)
* [RandomNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.RandomNonce)

## See also
* [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.DecryptData) method
* [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) class
* [EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptData) method
* [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream) class