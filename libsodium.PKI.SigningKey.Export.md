# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Export

## Method Signatures
```xojo
 Function Export(Optional Passwd As libsodium.Password) As MemoryBlock
 Function Export(SaveTo As FolderItem, Optional Passwd As libsodium.Password, OverWrite As Boolean = False) As Boolean
```

## Parameters
#### `Export(Password) As MemoryBlock`
|Name|Type|Comment|
|----|----|-------|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. A password used to encrypt the exported key|

#### `Export(FolderItem, Password, Boolean) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|SaveTo|FolderItem|The location to save the exported key to.|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. A password used to encrypt the exported key|
|OverWrite|Boolean|Optional. If `True`, an existing `SaveTo` file is overwritten.|

## Return value
#### `Export(Password) As MemoryBlock`
The exported key pair.

#### `Export(FolderItem, Password, Boolean) As Boolean`
Returns `True` if the operation succeeded.

## Remarks
Caution: This method exports the _private_ key. Use [ForeignKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Export) to export the _public_ key.

***
This method exports the private half of the `SigningKey` in a format that is understood by [SigningKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Import). Pass a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) to encrypt the key before exporting.

The exported key includes only the private half of the key pair. To export the public half (i.e. share it publicly) create an instance of [ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey) from your `SigningKey`, and [export the ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Export).