# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Import

## Method Signature
```realbasic
 Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.PKI.SigningKey
 Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.PKI.SigningKey
```

## Parameters
## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock or FolderItem|An exported SigningKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password used to encrypt the exported key|

## Return value
An instance of [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) containing the imported key pair, or `Nil` on error.

## Remarks
Import an `SigningKey` that was exported using [SigningKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Export)
