# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Import

## Method Signature
```xojo
 Shared Function Import(ExportedKey As FolderItem, Optional Passwd As libsodium.Password) As libsodium.PKI.SigningKey
 Shared Function Import(ExportedKey As MemoryBlock, Optional Passwd As libsodium.Password) As libsodium.PKI.SigningKey
```

## Parameters
### `Import(FolderItem, Password) As SigningKey`
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|FolderItem|An exported SigningKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. If specified, the password needed to decrypt the exported key.|


### `Import(MemoryBlock, Password) As SigningKey`
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock|An exported SigningKey|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. If specified, the password needed to decrypt the exported key.|

## Return value
An instance of [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) containing the imported key pair, or `Nil` on error.

## Remarks
Import an `SigningKey` that was exported using [SigningKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Export)
