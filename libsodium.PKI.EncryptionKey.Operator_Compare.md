# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Operator_Compare

## Method Signature
```realbasic
Function Operator_Compare(OtherKey As libsodium.PKI.EncryptionKey) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherKey|[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)|The key to compare to `Self`.|

## Return value
This method returns `0` if `OtherKey` and `Self` are identical.

## Remarks
This method overloads the comparison operator (`=`) allowing direct comparisons between instances of `EncryptionKey`. 

The comparison operation itself is a [constant-time binary comparison](https://github.com/charonn0/RB-libsodium/wiki/libsodium.StrComp) of the **private key** halves of both key pairs; the public halves are not compared.

If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.
