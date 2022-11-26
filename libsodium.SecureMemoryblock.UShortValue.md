# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).UShortValue

## Method Signatures
```realbasic
 Function UShortValue(Offset As UInt64) As UShort
 Sub UShortValue(Offset As UInt64, Assigns NewUShort As UShort)
```

## Parameters
#### `UShortValue(UInt64) As UShort`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to read a UShort at.|

#### `UShortValue(UInt64, Assigns UShort)`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to write a UShort at.|
|NewUShort|Color|The UShort to write.|


## Remarks
Gets and sets the UShort at the specified offset.