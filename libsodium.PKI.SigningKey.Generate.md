# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Generate

## Method Signature
```realbasic
  Shared Function Generate(Optional SeedData As MemoryBlock) As libsodium.PKI.SigningKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|SeedData|MemoryBlock|Optional. A random seed (exactly `crypto_sign_SEEDBYTES` long).|

## Return value
An instance of [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) containing the newly generated key pair, or `Nil` on error.

## Remarks
Randomly generates a new `SigningKey` pair, optionally using the specified seed.