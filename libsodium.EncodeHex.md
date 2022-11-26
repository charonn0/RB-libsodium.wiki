# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).EncodeHex

## Method Signature
```realbasic
 Protected Function EncodeHex(BinaryData As MemoryBlock, ToUppercase As Boolean = True) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|BinaryData|MemoryBlock|The data to be encoded.|
|ToUpperCase|Boolean|Optional. If `True` (default) then the output is converted to uppercase.|

## Return value
The encoded data, or `Nil` on error.

## Remarks
This method encodes the `BinaryData` as an ASCII string of hexadecimal values.

## See also
* [DecodeHex](https://github.com/charonn0/RB-libsodium/wiki/libsodium.DecodeHex)
* [Hexadecimal encoding](https://download.libsodium.org/doc/helpers/#hexadecimal-encodingdecoding) in the libsodium documentation.