# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret).Constructor

## Method Signatures
```vbnet
 Sub Constructor(RecipientPublicKey As MemoryBlock, SenderPrivateKey As libsodium.PKI.EncryptionKey)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RecipientPublicKey|MemoryBlock|The public half of the recipient's key pair..|
|SenderPrivateKey|[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)|The sender's key pair.|

## Remarks
Derives the shared secret key from the public half of the recipient's key pair and the private half of the sender's key pair.