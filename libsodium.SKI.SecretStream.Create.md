# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).Create

## Method Signatures
```realbasic
 Shared Function Create(Key As libsodium.SKI.KeyContainer, OutputStream As Writeable) As libsodium.SKI.SecretStream
 Shared Function Create(Key As libsodium.PKI.SharedSecret, OutputStream As Writeable) As libsodium.SKI.SecretStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Key|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey) or [SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret)|A secret or shared key.|
|OutputStream|`Writeable`|The output stream to which encrypted data will be written.|

## Return value
An instance of [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream), or `Nil` on error. 

## Remarks
Creates a `SecretStream` in encryption mode.
