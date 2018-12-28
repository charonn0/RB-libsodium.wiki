# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).Create

## Method Signature
```vbnet
 Shared Function Create(Key As libsodium.SKI.KeyContainer, OutputStream As Writeable) As libsodium.SKI.SecretStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Key|[KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)|A secret key, shared key, or encryption key.|
|OutputStream|`Writeable`|The output stream to which encrypted data will be written.|

## Return value
An instance of [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream), or `Nil` on error. 

## Remarks
Creates a `SecretStream` in encryption mode.
