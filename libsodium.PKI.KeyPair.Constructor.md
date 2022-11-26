# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[KeyPair](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.KeyPair).Constructor

## Method Signature
```realbasic
Protected Sub Constructor(PrivateKeyData As MemoryBlock, PublicKeyData As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|PrivateKeyData|MemoryBlock|The private half of the keypair.|
|PublicKeyData|MemoryBlock|The public half of the keypair.|

## Remarks
Securely stores the key pair. If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.
