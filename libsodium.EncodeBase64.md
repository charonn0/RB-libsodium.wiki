# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).EncodeBase64

## Method Signature
```realbasic
 Protected Function EncodeBase64(BinaryData As MemoryBlock, Type As libsodium.Base64Variant = libsodium.Base64Variant.Original) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|BinaryData|MemoryBlock|The data to be encoded.|
|Type|[Base64Variant](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Base64Variant)|Optional. The variant of base64 encoding to use.|

## Return value
The encoded data, or `Nil` on error.

## Remarks
This method encodes the `BinaryData` as a Base64 string.

## See also
* [Base64 encoding](https://libsodium.gitbook.io/doc/helpers#base64-encoding-decoding) in the libsodium documentation.
* [DecodeBase64](https://github.com/charonn0/RB-libsodium/wiki/libsodium.DecodeBase64)