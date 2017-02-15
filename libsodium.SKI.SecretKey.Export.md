# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Export

##Method Signatures
```vbnet
 Function Export(Optional Passwd As libsodium.Password) As MemoryBlock
 Function Export(SaveTo As FolderItem, Optional Passwd As libsodium.Password, OverWrite As Boolean = False) As Boolean
```

##Parameters
####`Export(Password) As MemoryBlock`
|Name|Type|Comment|
|----|----|-------|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. A password used to encrypt the exported key|

####`Export(FolderItem, Password, Boolean) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|SaveTo|FolderItem|The location to save the exported key to.|
|Passwd|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. A password used to encrypt the exported key|
|OverWrite|Boolean|Optional. If `True`, an existing `SaveTo` file is overwritten.|

##Return value
####`Export(Password) As MemoryBlock`
The exported key pair.

####`Export(FolderItem, Password, Boolean) As Boolean`
Returns `True` if the operation succeeded.

##Remarks
This method exports the `SecretKey` in a format that is understood by [SecretKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Import). Pass a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) to encrypt the private half of the key before exporting.
