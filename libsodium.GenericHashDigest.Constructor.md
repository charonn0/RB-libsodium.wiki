# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[GenericHashDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest).Constructor

##Method Signatures
```vbnet
 Sub Constructor(Type As libsodium.HashType = libsodium.HashType.Generic)
 Sub Constructor(KeyData As MemoryBlock, HashSize As UInt32)
```

##Parameters
####`Constructor(libsodium.HashType)`
|Name|Type|Comment|
|----|----|-------|
|Type|[HashType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.HashType)|Optional. The type of hash (Default is BLAKE2b)|

####`Constructor(MemoryBlock, UInt32)`
|Name|Type|Comment|
|----|----|-------|
|KeyData|MemoryBlock|The key for keyed hashing.|
|HashSize|UInt32|The size of the hash output, in bytes.|


##Remarks
Creates a new generic hash processor.