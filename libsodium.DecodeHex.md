# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).DecodeHex

## Method Signature
```realbasic
 Protected Function DecodeHex(HexData As MemoryBlock, IgnoredChars As String = "") As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|HexData|MemoryBlock|The ASCII hex string to be decoded.|
|IgnoredChars|String|Optional. A list of characters to ignore in the `HexData`.|

## Return value
The decoded data, or `Nil` on error.

## Remarks
This method decodes an ASCII string of hexadecimal values. 

## See also
* [EncodeHex](https://github.com/charonn0/RB-libsodium/wiki/libsodium.EncodeHex)
* [Hexadecimal encoding](https://download.libsodium.org/doc/helpers/#hexadecimal-encodingdecoding) in the libsodium documentation.