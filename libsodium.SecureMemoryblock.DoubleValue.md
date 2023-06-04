# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).DoubleValue

## Method Signatures
```realbasic
 Function DoubleValue(Offset As UInt64) As Double
 Sub DoubleValue(Offset As UInt64, Assigns NewDouble As Double)
```

## Parameters
#### `DoubleValue(UInt64) As Double`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to read a Double at.|

#### `DoubleValue(UInt64, Assigns Double)`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to write a Double at.|
|NewDouble|Double|The Double to write.|


## Remarks
Gets and sets the Double at the specified offset.