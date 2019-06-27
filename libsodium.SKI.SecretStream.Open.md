# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).Open

## Method Signatures
```vbnet
 Shared Function Open(Key As libsodium.SKI.KeyContainer, InputStream As Readable, DecryptHeader As FolderItem, HeaderPassword As libsodium.Password = Nil) As libsodium.SKI.SecretStream
 Shared Function Open(Key As libsodium.SKI.KeyContainer, InputStream As Readable, DecryptHeader As MemoryBlock, HeaderPassword As libsodium.Password = Nil) As libsodium.SKI.SecretStream
```

## Parameters
### `Open(libsodium.SKI.KeyContainer, Readable, FolderItem, libsodium.Password) As libsodium.SKI.SecretStream`
|Name|Type|Comment|
|----|----|-------|
|Key|[KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)|A secret key, shared key, or encryption key.|
|InputStream|`Readable`|The input stream from which encrypted data will be read.|
|DecryptHeader|`FolderItem`|The exported decryption header.|
|HeaderPassword|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password to decrypt the exported `DecryptHeader`.|

### `Open(libsodium.SKI.KeyContainer, Readable, MemoryBlock, libsodium.Password) As libsodium.SKI.SecretStream`
|Name|Type|Comment|
|----|----|-------|
|Key|[KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)|A secret key, shared key, or encryption key.|
|InputStream|`Readable`|The input stream from which encrypted data will be read.|
|DecryptHeader|`MemoryBlock`|The decryption header.|
|HeaderPassword|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password to decrypt the exported `DecryptHeader`.|

## Return value
An instance of [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream), or `Nil` on error. 

## Remarks
Creates a `SecretStream` in decryption mode.
