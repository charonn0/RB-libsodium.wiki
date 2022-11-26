# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).ShortHash

## Method Signature
```realbasic
 Protected Function ShortHash(InputData As MemoryBlock, Key As MemoryBlock) As UInt64
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data to be hashed.|
|Key|MemoryBlock|Optional. The key for keyed hashing.|

## Return value
The hash value, or `0` on error.

## Remarks
This method outputs short but unpredictable (without knowing the secret key) values suitable for tasks like hash tables, bloom filters, and integrity checking in interactive protocols; this method is optimized for short inputs.

The output of this method is only 64 bits. Therefore, it should **not** be considered collision-resistant.

## See also
* [GenericHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHash)
* [SHA512](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SHA512)
* [SHA256](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SHA256)
* [Short input hashing](https://download.libsodium.org/doc/hashing/short-input_hashing.html) in the libsodium documentation.
* [SipHash on Wikipedia](https://en.wikipedia.org/wiki/SipHash)