# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).Import

## Method Signatures
```realbasic
  Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.PKI.ForeignKey
  Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.PKI.ForeignKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock or FolderItem|An exported ForeignKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password used to encrypt the exported key|

## Return value
An instance of [ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey) containing the imported key, or `Nil` on error. 

## Remarks
Import a `ForeignKey` that was exported using [ForeignKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Export). Pass the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) if the key was encrypted when it was exported.

The type of key (encryption, signature, or unknown) is detected automatically. Query the [Type property](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Type) of the returned ForeignKey instance to determine the type.
