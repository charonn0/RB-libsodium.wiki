# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).Size

## Method Signature
```realbasic
 Function Size() As UInt64
```

## Remarks
Returns the size of the SecureMemoryBlock, in bytes. This does not correspond to the amount of memory allocated due to the addition of guard pages and canaries. This value is readable even if the [ProtectionLevel=NoAccess](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.ProtectionLevel).