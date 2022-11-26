# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Generate

## Method Signature
```realbasic
 Shared Function Generate(Optional SeedData As MemoryBlock) As libsodium.PKI.EncryptionKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|SeedData|MemoryBlock|Optional. A random seed (exactly `crypto_box_SEEDBYTES` long).|

## Return value
An instance of [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) containing the newly generated key pair, or `Nil` on error.

## Remarks
Randomly generates a new `EncryptionKey` pair, optionally using the specified seed.

## See also
* [EncryptionKey.RandomSeed](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.RandomSeed)