# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret).RandomNonce

## Method Signature
```realbasic
 Function RandomNonce() As MemoryBlock
```

## Return value
Unpredictable bytes that are suitable to be used as a Nonce for use with an EncryptionKey.

## Remarks
Calls [EncryptionKey.RandomNonce](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey.RandomNonce).