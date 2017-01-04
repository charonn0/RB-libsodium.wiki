# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Derive

##Method Signature
```vbnet
  Shared Function Derive(PrivateKeyData As MemoryBlock) As libsodium.PKI.SigningKey
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|PrivateKeyData|MemoryBlock|The user's private key (exactly `crypto_scalarmult_BYTES` long).|

##Return value
An instance of [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) containing the derived key pair, or `Nil` on error.

##Remarks
Given a user's private key, this method derives an `SigningKey` pair
