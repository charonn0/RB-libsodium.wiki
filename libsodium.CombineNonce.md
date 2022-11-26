# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).CombineNonce

## Method Signature
```realbasic
 Protected Function CombineNonce(Nonce1 As MemoryBlock, Nonce2 As MemoryBlock) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Nonce1|MemoryBlock|The nonce to combine with `Nonce2`|
|Nonce2|MemoryBlock|The nonce to combine with `Nonce1`|

## Return value
The combined nonce, or `Nil` on error.

## Remarks
This method combines two nonces.

## See also
* [IncrementNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.IncrementNonce)
* [CompareNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.CompareNonce)
