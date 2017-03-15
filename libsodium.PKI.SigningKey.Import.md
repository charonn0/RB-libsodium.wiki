# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Import

## Method Signature
```vbnet
  Shared Function Import(ExportedKey As MemoryBlock) As libsodium.PKI.SigningKey
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExportedKey|MemoryBlock|An exported SigningKey|

## Return value
An instance of [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) containing the imported key pair, or `Nil` on error.

## Remarks
Import an `SigningKey` that was exported using [SigningKey.Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Export)
