# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).SigningDigest

## Class Declaration
```realbasic
 Protected Class SigningDigest
```

## Remarks
This class generates a 512-bit hash digest of the input data and then signs or verifies the hash instead of the data. Use this class as an alternative to the [SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData) and [VerifyData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.VerifyData) methods to sign or verify messages that are too large to fit into memory. 

### Version note
Signatures generated with libsodium 1.0.11 or older are mutually incompatible with signatures generated with later versions. This is because the binding itself is providing equivalent, but not identical, behavior to the multipart signing API added in 1.0.12.


## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest.Constructor)
* [Process](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest.Process)
* [Reset](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest.Reset)
* [Sign](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest.Sign)
* [Verify](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest.Verify)
