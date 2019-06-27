# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).Constructor

## Method Signature
```vbnet
 Sub Constructor(Buffer As MemoryBlock, Key As libsodium.SKI.KeyContainer, DecryptHeader As MemoryBlock = Nil, HeaderPassword As libsodium.Password = Nil)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Buffer|MemoryBlock|The buffer containing encrypted data, or to which encrypted data should be written.|
|Key|[KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)|A secret key, shared key, or encryption key.|
|DecryptHeader|MemoryBlock|The decryption header (decryption only.)|
|HeaderPassword|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|Optional. The password to decrypt the exported `DecryptHeader` (decryption only.)|

## Remarks
Constructs an in-memory `SecretStream`. If the `Buffer` size is zero then an encryption stream is created, otherwise a decryption stream is
created. Decryption requires the [original decryption header](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.ExportDecryptionHeader) used to encrypt the stream.

If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.
