# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Operator_Compare

## Method Signatures
```realbasic
 Function Operator_Compare(OtherKey As libsodium.PKI.SigningKey) As Int32
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherKey|[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey)|The key to compare to `Self`.|

## Return value
This method returns `0` if `OtherKey` and `Self` are identical.

## Remarks
This method overloads the comparison operator (`=`) allowing direct comparisons between instances of `SigningKey`. 

The comparison operation itself is a [constant-time binary comparison](https://github.com/charonn0/RB-libsodium/wiki/libsodium.StrComp) of the **private key** halves of both key pairs; the public halves are not compared.
