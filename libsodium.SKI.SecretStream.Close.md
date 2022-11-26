# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).Close

## Method Signature
```realbasic
 Sub Close()
```

## Remarks
Closes the stream and releases all resources. If there are any bytes remaining in the write buffer then they are [padded](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PadData) to fill a full block and written to the stream with the `TAG_FINAL` tag.