# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).RandomSeed

## Method Signature
```realbasic
 Shared Function RandomSeed() As MemoryBlock
```

## Return value
Returns unpredictable bytes that are suitable to be used as a seed for [EncryptionKey.Generate](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Generate) method.