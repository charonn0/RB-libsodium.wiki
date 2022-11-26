# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).IsZero

## Method Signatures
```realbasic
 Function IsZero(Offset As Int32 = 0, Length As Int32 = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Int32|Optional. If specified, the offset to begin checking for zeroes.|
|Length|Int32|Optional. If specified, the number of bytes to check for zero.|

## Remarks
This method returns True if the `SecureMemoryBlock` contains only zeroes. It returns False if non-zero bits are found. Execution time is constant for a given length.