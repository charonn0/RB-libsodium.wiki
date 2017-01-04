# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).RandomPrivateKey

##Method Signature
```vbnet
 Shared Function RandomPrivateKey() As MemoryBlock
```

##Return value
Random bytes that are suitable to be used as the private key half of an `EncryptionKey`. To derive the corresponding public key half use the [EncryptionKey.Derive](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.Derive) method.