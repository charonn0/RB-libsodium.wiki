# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).Constructor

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
Instantiates the `ForeignKey` using the public half of the specified key pair. To construct an instance of `ForeignKey` from the public half of a key pair, use [ForeignKey.Operator_Convert(String)](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Operator_Convert).