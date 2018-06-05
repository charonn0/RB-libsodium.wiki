# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret).DeriveSharedSecret

## Method Signatures
```vbnet
  Shared Function DeriveSharedSecret(RecipientPublicKey As MemoryBlock, SenderPrivateKey As libsodium.PKI.EncryptionKey) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RecipientPublicKey|MemoryBlock|The public half of the recipient's key pair..|
|SenderPrivateKey|[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)|The sender's key pair.|

## Return value
The shared secret data.

## Remarks
Computes a shared secret (_**NOT** a key_) given a `SenderPrivateKey` and `RecipientPublicKey`. 

The return value represents the X coordinate of a point on the curve. As a result, the number of possible keys is limited to the group size (≈2^252), and the key distribution is not uniform. 

For this reason, instead of directly using the return value as a shared key, it is recommended to use:
```vbnet
  GenericHash(return value + RecipientPublicKey + SenderPrivateKey)
```
Or just use the [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Constructor) method.