# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).Export

## Method Signatures
```realbasic
 Function Export(SaveTo As FolderItem, Optional Passwd As libsodium.Password, OverWrite As Boolean = False) As Boolean
 Function Export(Optional Passwd As libsodium.Password) As MemoryBlock
```

## Parameters
#### `Export(FolderItem, libsodium.Password, Boolean) As Boolean`

|Name|Type|Comment|
|----|----|-------|
|SaveTo|FolderItem|The file to export the key to.|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password with which to encrypt the key before exporting.|
|Overwrite|Boolean|Optional. If `True`, existing files are overwritten.|

#### `Export(libsodium.Password) As MemoryBlock`

|Name|Type|Comment|
|----|----|-------|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password with which to encrypt the key before exporting.|

## Remarks
Exports the `ForeignKey` in a format that is understood by [ForeignKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Import).