# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).UShortValue

## Method Signatures
```realbasic
 Function UShortValue(Offset As UInt64) As UInt16
 Sub UShortValue(Offset As UInt64, Assigns NewInt As UInt16)
```

## Parameters
#### `UShortValue(UInt64) As UInt16`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to read a UInt16 at.|

#### `UShortValue(UInt64, Assigns UInt16)`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to write a UInt16 at.|
|NewInt|UInt16|The UInt16 to write.|


## Remarks
Gets and sets the UShort at the specified offset.