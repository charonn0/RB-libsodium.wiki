# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).UnpadData

## Method Signature
```realbasic
 Protected Sub UnpadData(ByRef Data As MemoryBlock, BlockSize As UInt32)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|MemoryBlock|The memory to be unpadded.|
|BlockSize|UInt32|The size of the blocks (See remarks)|

## Remarks
This method removes the padding that was applied by the [PadData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PadData) method. If the `Data` is not padded then an exception will be raised.
