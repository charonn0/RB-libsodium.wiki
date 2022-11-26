# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).PadData

## Method Signature
```realbasic
 Protected Sub PadData(ByRef Data As MemoryBlock, BlockSize As UInt32)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|MemoryBlock|The memory to be padded.|
|BlockSize|UInt32|The size of the blocks (See remarks)|

## Remarks
This method pads the `Data` until its size is a multiple of the `BlockSize`, using the ISO/IEC 7816-4 padding algorithm.

## See also
* [UnpadData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.UnpadData)
