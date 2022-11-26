# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest).Verify

## Method Signature
```realbasic
 Function Verify(SenderKey As libsodium.PKI.ForeignKey, Signature As MemoryBlock) As Boolean
```

## Remarks
Finalizes the hash operation and then verifies the `Signature` with the `SenderKey`. Returns `True` if the `Signature` is valid. After calling this method (regardless of success) no other methods (Process, Sign, etc.) may be called nor can this method be called twice.