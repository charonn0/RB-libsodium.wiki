# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest).Sign

## Method Signature
```realbasic
 Function Sign(SenderKey As libsodium.PKI.SigningKey) As MemoryBlock
```

## Remarks
Finalizes the hash operation and then signs the result with the `SenderKey`. On success the signature is returned; on error Nil is returned. After calling this method (regardless of success) no other methods (Process, Verify, etc.) may be called nor can this method be called twice.