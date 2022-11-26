# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Import

## Method Signatures
```realbasic
  Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.PKI.EncryptionKey
  Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.PKI.EncryptionKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock or FolderItem|An exported EncryptionKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password used to encrypt the exported key|

## Return value
An instance of [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) containing the imported key pair, or `Nil` on error. 

## Remarks
Import an `EncryptionKey` that was exported using [EncryptionKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Export). Pass the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) if the imported key was encrypted.
