# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).Long

## Method Signatures
```realbasic
 Function Long(Offset As ULong) As Long
 Sub Long(Offset As ULong, Assigns NewLong As Long)
```

## Parameters
#### `Long(ULong) As Long`
|Name|Type|Comment|
|----|----|-------|
|Offset|ULong|The offset, in bytes, to read a Long at.|

#### `Long(ULong, Assigns Long)`
|Name|Type|Comment|
|----|----|-------|
|Offset|ULong|The offset, in bytes, to write a Long at.|
|NewLong|Color|The Long to write.|


## Remarks
Gets and sets the Long at the specified offset.