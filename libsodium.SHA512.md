# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).SHA512

## Method Signature
```realbasic
 Protected Function SHA512(InputData As MemoryBlock) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data to be hashed.|

## Return value
The hash value, or `Nil` on error.

## Remarks
Generates a SHA512 digest of the InputData.

## See also
* [GenericHashDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest)
* [Generic hashing](https://download.libsodium.org/doc/hashing/generic_hashing.html) in the libsodium documentation.