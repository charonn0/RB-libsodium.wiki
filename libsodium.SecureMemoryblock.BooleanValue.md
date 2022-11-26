# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).BooleanValue

## Method Signatures
```realbasic
 Function BooleanValue(Offset As UInt64) As Boolean
 Sub BooleanValue(Offset As UInt64, Assigns NewBool As Boolean)
```

## Parameters
#### `BooleanValue(UInt64) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to read a Boolean value at.|

#### `BooleanValue(UInt64, Assigns Boolean)`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to write a Boolean value at.|
|NewBool|Boolean|The boolean value to write.|


## Remarks
Gets and sets the Boolean value at the specified offset.