# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).Operator_Convert

## Method Signature
```realbasic
 Sub Operator_Convert(FromString As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FromString|String|The key string to create a `ForeignKey` instance for.|

## Remarks
This method overloads the conversion operator (`=`) allowing direct conversion from a String into a new instance of `ForeignKey`. 