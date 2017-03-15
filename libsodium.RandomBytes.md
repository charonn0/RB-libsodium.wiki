# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).RandomBytes

## Method Signature
```vbnet
 Protected Function RandomBytes(Count As UInt64) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|UInt64|The number of unpredictable bytes to generate.|

## Return value
A MemoryBlock containing exactly `Count` unpredictable bytes, or `Nil` on error.

## Remarks
Generates a MemoryBlock filled with the requested number of unpredictable bytes. Data returned from this function is suitable for use as a random key, nonce, or salt.

## See also
* [RandomUInt32](https://github.com/charonn0/RB-libsodium/wiki/libsodium.RandomUInt32)
* [Generating random data](https://download.libsodium.org/doc/generating_random_data/) in the libsodium documentation.