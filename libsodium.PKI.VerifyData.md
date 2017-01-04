# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).VerifyData

##Method Signature
```vbnet
 Protected Function VerifyData(SignedMessage As MemoryBlock, SignerPublicKey As MemoryBlock, DetachedSignature As MemoryBlock = Nil) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|SignedMessage|MemoryBlock|The data to be verified.|
|SignerPublicKey|MemoryBlock|The public half of the signer's key pair.|
|DetachedSignature|MemoryBlock|Optional. The detached signature.|

##Return value
Returns `True` if the signature is valid for the data.

##Remarks
Validates a `SignedMessage` using the public half of the specified Ed25519 key pair. By default, the message and signature are concatenated; pass the signature as the optional third parameter if you have a detached signature.

##See also
* [SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData)
* [Public key signatures](https://download.libsodium.org/doc/public-key_cryptography/public-key_signatures.html) in the libsodium documentation.