# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[PublicKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey).Import

## Method Signatures
```realbasic
  Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.PKI.PublicKey
  Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.PKI.PublicKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock or FolderItem|An exported PublicKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password used to encrypt the exported key|

## Return value
An instance of [PublicKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey) containing the imported key, or `Nil` on error. 

## Remarks
Import a `PublicKey` that was exported using [PublicKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Export). Pass the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) if the key was encrypted when it was exported.

The type of key (encryption, signature, or unknown) is detected automatically. Query the [Type property](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Type) of the returned PublicKey instance to determine the type.
