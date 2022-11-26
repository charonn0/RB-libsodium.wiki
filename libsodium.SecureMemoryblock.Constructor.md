# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).Constructor

## Method Signatures
```realbasic
 Sub Constructor(RealMB As Ptr, RealSize As UInt64)
 Sub Constructor(Size As UInt64)
```

## Parameters
### `Constructor(Ptr, UInt64)`
|Name|Type|Comment|
|----|----|-------|
|RealMB|`Ptr`|A pointer to some memory to be managed by the SecureMemoryBlock.|
|RealSize|`UInt64`|The size of the memory block pointed to by `RealMB`.|

### `Constructor(UInt32)`
|Name|Type|Comment|
|----|----|-------|
|Size|`UInt32`|The size of the new memory block to be allocated.|


## Remarks
Constructs a new instance of SecureMemoryBlock, either by taking ownership of an existing pointer or by allocating new memory from the heap.