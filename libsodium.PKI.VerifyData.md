# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).VerifyData

## Method Signatures
```xojo
 Protected Function VerifyData(SignedMessage As MemoryBlock, SignerPublicKey As libsodium.PKI.ForeignKey) As MemoryBlock
 Protected Function VerifyData(SignedMessage As MemoryBlock, SignerPublicKey As libsodium.PKI.ForeignKey, DetachedSignature As MemoryBlock) As Boolean

```

## Parameters
#### `VerifyData(MemoryBlock, ForeignKey) As MemoryBlock`
|Name|Type|Comment|
|----|----|-------|
|SignedMessage|MemoryBlock|The data, with attached signature, to be verified.|
|SignerPublicKey|[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey)|The public half of the signer's key pair.|

#### `VerifyData(MemoryBlock, ForeignKey, MemoryBlock) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|SignedMessage|MemoryBlock|The data to be verified.|
|SignerPublicKey|[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey)|The public half of the signer's key pair.|
|DetachedSignature|MemoryBlock|The detached signature.|

## Return value
For detached signatures this method returns `True` if the signature is valid, and `False` otherwise.

For concatenated signatures this method returns the message without the signature if the signature is valid, and `Nil` otherwise.

## Remarks
Validates a `SignedMessage` using the public half of the specified Ed25519 key pair. 

## See also
* [SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData)
* [Public key signatures](https://download.libsodium.org/doc/public-key_cryptography/public-key_signatures.html) in the libsodium documentation.