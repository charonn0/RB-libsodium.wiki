# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret).DeriveSharedSecret

## Method Signatures
```realbasic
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
**WARNING: This is (probably) not the method you are looking for. You probably want [SharedSecret.Constructor(RecipientPublicKey, SenderPrivateKey)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Constructor).**

Computes a shared secret (_**NOT** a key_) given a `SenderPrivateKey` and `RecipientPublicKey`. 

The return value represents the X coordinate of a point on the curve. As a result, the number of possible keys is limited to the group size (≈2<sup>252</sup>; smaller than the key space), and the key distribution is not uniform. In addition, different values of `RecipientPublicKey` and `SenderPrivateKey` may return the same X coordinate.

For this reason, instead of directly using the return value as a shared key, it is recommended to [generate a hash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHash) of the return value concatenated with both users' public keys:

```realbasic
  Dim secret As MemoryBlock = libsodium.PKI.SharedSecret.DeriveSharedSecret(RecipientPublicKey, SenderPrivateKey)
  Dim key As String = libsodium.GenericHash(secret + RecipientPublicKey + SenderPublicKey)
```
Or just use the [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret.Constructor) method which does this automatically:

```realbasic
  Dim key As New libsodium.PKI.SharedSecret(RecipientPublicKey, SenderPrivateKey)