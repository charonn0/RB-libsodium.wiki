# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).RandomBytes

## Method Signature
```realbasic
 Protected Function RandomBytes(Count As UInt32, Optional Seed As MemoryBlock) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|UInt32|The number of unpredictable bytes to generate.|
|Seed|MemoryBlock|Optional. The data to seed the PRNG with. (See remarks)|

## Return value
A MemoryBlock containing exactly `Count` unpredictable bytes, or `Nil` on error.

## Remarks
Generates a MemoryBlock filled with the requested number of unpredictable bytes. Data returned from this function is suitable for use as a random key, nonce, or salt.

If the optional `Seed` value is specified then this operation is deterministic. The `Seed` must be exactly `randombytes_SEEDBYTES`(32) bytes long.

## See also
* [RandomUInt32](https://github.com/charonn0/RB-libsodium/wiki/libsodium.RandomUInt32)
* [Generating random data](https://download.libsodium.org/doc/generating_random_data/) in the libsodium documentation.