# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).RandomNonce

## Method Signature
```realbasic
 Shared Function RandomNonce() As MemoryBlock
```

## Return value
Unpredictable bytes that are suitable to be used as a Nonce for use with an `EncryptionKey`.
