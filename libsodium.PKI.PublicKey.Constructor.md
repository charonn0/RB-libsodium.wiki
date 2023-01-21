# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[PublicKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey).Constructor

## Method Signatures
```realbasic
 Sub Constructor(FromKey As libsodium.PKI.EncryptionKey)
 Sub Constructor(FromKey As libsodium.PKI.SigningKey)
```

## Parameters
#### `Constructor(libsodium.PKI.EncryptionKey)`

|Name|Type|Comment|
|----|----|-------|
|FromKey|[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)|The Encryption key pair whose public key is to be used.|

#### `Constructor(libsodium.PKI.SigningKey)`

|Name|Type|Comment|
|----|----|-------|
|FromKey|[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey)|The signing key pair whose public key is to be used.|

## Remarks
Instantiates the `PublicKey` using the public half of the specified key pair. To construct an instance of `PublicKey` from the public half of a key pair, use [PublicKey.Operator_Convert(String)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Operator_Convert).