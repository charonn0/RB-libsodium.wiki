# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Export

##Method Signature
```vbnet
 Function Export() As MemoryBlock
```

##Return value
The exported key pair.

##Remarks
This method exports the `EncryptionKey` in a format that is understood by [EncryptionKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Import).