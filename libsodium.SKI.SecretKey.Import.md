# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Import

## Method Signatures
```realbasic
  Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.SKI.SecretKey
  Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.SKI.SecretKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock or FolderItem|An exported SecretKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password used to encrypt the exported key|

## Return value
An instance of [SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey) containing the imported key, or `Nil` on error. 

## Remarks
Imports a `SecretKey` that was exported using [SecretKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Export). Pass the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) if the imported key was encrypted.
