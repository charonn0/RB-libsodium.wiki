# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password).Operator_Convert

## Method Signature
```realbasic
 Sub Operator_Convert(FromString As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FromString|String|The password string to create a `Password` instance for.|

## Remarks
This method overloads the conversion operator (`=`) allowing direct conversion from a String into a new instance of `Password`. 