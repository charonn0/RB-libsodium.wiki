# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).ConvertSigningKey

##Method Signatures
```vbnet
 Function ConvertSigningKey() As libsodium.PKI.ForeignKey
```

##Remarks
Converts the `ForeignKey` from Ed25519 to Curve25519, and returns it as a new instance of `ForeignKey`.