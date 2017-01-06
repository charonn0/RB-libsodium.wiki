# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Import

##Method Signature
```vbnet
  Shared Function Import(ExportedKey As MemoryBlock) As libsodium.PKI.EncryptionKey
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock|An exported EncryptionKey|

##Return value
An instance of [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) containing the imported key pair, or `Nil` on error.

##Remarks
Import an `EncryptionKey` that was exported using [EncryptionKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Export)
