# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[GenericHashDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest).Constructor

## Method Signatures
```realbasic
 Sub Constructor(Type As libsodium.HashType = libsodium.HashType.Generic, KeyData As MemoryBlock = Nil)
 Sub Constructor(KeyData As libsodium.Password, Salt As MemoryBlock, Type As libsodium.HashType = libsodium.HashType.Generic)
 Sub Constructor(HashSize As UInt32, KeyData As MemoryBlock)
```

## Parameters
#### `Constructor(libsodium.HashType, MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|Type|[HashType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.HashType)|Optional. The type of hash (Default is BLAKE2b)|
|KeyData|MemoryBlock|Optional. The key for keyed hashing.|

#### `Constructor(libsodium.Password, MemoryBlock, libsodium.HashType)`

|Name|Type|Comment|
|----|----|-------|
|KeyData|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|The password from which to derive a hashing key.|
|Salt|MemoryBlock|Optional. A [random salt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.RandomSalt) for the key derivation algorithm.|
|Type|[HashType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.HashType)|Optional. The type of hash (Default is BLAKE2b)|

#### `Constructor(UInt32, MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|HashSize|UInt32|The size of the hash output, in bytes.|
|KeyData|MemoryBlock|The key for keyed hashing.|


## Remarks
Creates a new generic hash processor.