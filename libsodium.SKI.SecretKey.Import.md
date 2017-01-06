# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Import

##Method Signature
```vbnet
  Shared Function Import(ExportedKey As MemoryBlock) As libsodium.SKI.SecretKey
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock|An exported SecretKey|

##Return value
An instance of [SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey) containing the imported key, or `Nil` on error.

##Remarks
Import an `SecretKey` that was exported using [SecretKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey.Export)
