# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Export

##Method Signature
```vbnet
 Function Export() As MemoryBlock
```

##Return value
The exported key pair.

##Remarks
This method exports the `SecretKey` in a format that is understood by [SecretKey.Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Import).