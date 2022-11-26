# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).UnsealData

## Method Signature
```realbasic
 Protected Function UnsealData(SealedBox As MemoryBlock, RecipientPrivateKey As libsodium.PKI.EncryptionKey) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|SealedBox|MemoryBlock|The data to be decrypted.|
|RecipientPrivateKey|[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)|The private half of the recipient's encryption key pair.|


## Return value
The decrypted and authenticated `SealedBox` data, or `Nil` on error.

## Remarks
Decrypts and authenticates the `SealedBox` data.

## See also
* [SealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SealData)
* [Sealed boxes](https://download.libsodium.org/doc/public-key_cryptography/sealed_boxes.html) in the libsodium documentation.