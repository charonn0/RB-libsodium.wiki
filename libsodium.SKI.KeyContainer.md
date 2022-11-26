# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).KeyContainer

## Class Declaration
```realbasic
 Protected Class KeyContainer
```

## Remarks
This class provides secure containment for sensitive data held in memory, typically a cryptographic key. 

To protect the key data from overflow and underflow attacks the data is stored in a [SecureMemoryBlock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock). This means the data resides on its own page of heap-allocated memory and is surrounded by "guard" pages. The memory is further protected by system features for marking pages as non-swappable and non-readable.

In addition, the key data is encrypted using a randomly-generated ephemeral key.

The KeyContainer is used internally to store [SecretKeys](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey), [SharedSecrets](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret), the private halves of [Encryption](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) and [Signing](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) keys, and [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) data.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer.Constructor)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer.Operator_Compare)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer.Value)
