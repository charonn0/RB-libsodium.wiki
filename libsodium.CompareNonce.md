# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).CompareNonce

## Method Signature
```vbnet
 Protected Function CompareNonce(Nonce1 As MemoryBlock, Nonce2 As MemoryBlock) As Int32
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Nonce1|MemoryBlock|The nonce to compare to `Nonce2`|
|Nonce2|MemoryBlock|The nonce to compare to `Nonce1`|

## Return value
The combined nonce, or `Nil` on error.

## Remarks
This method compares `Nonce1` to `Nonce2` in constant time, and returns 0 if they are equal, +1 if `Nonce1` is greater, or -1 if `Nonce2` is greater.

## See also
* [IncrementNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.IncrementNonce)
* [CombineNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.CombineNonce)
