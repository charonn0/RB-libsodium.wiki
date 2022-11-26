# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).ZeroFill

## Method Signatures
```realbasic
 Sub ZeroFill(Offset As Int32 = 0, Length As Int32 = -1)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Offset|Int32|Optional. If specified, the offset to begin zeroing at.|
|Length|Int32|Optional. If specified, the number of bytes to zero.|

## Remarks
Fills the `SecureMemoryBlock` with zeroes, overwriting any previous data. This method is called automatically by the `Destructor`.