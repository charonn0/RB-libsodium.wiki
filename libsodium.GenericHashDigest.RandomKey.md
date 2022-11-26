# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[GenericHashDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest).RandomKey

## Method Signature
```realbasic
  Shared Function RandomKey(Type As libsodium.HashType = libsodium.HashType.Generic) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Type|[HashType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.HashType)|Optional. The type of hash (Default is BLAKE2b)|

## Return value
Unpredictable bytes suitable to be used as a key for keyed hashing.
