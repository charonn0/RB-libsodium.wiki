# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Export

##Method Signature
```vbnet
 Function Export() As MemoryBlock
```

##Return value
The exported key pair.

##Remarks
This method exports the `SigningKey` in a format that is understood by [SigningKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Import).