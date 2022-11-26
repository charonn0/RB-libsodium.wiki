# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).BlockSize

## Property declaration
```realbasic
 Dim BlockSize As Int32 = &hFFFF
```

## Remarks
Gets and sets the size of the blocks that are written/read when using the buffered write/read methods. The same block size must be used for both encryption and decryption. 

The [Close()](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Close) method pads the final block of encrypted data to equal the block size.