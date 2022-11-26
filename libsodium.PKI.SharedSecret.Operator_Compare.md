# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherSecret As libsodium.PKI.SharedSecret) As Int32
 Function Operator_Compare(OtherKey As String) As Int32
```

## Return value
Zero if the keys are equal, non-zero if they are not equal.

## Remarks
Performs a constant-time binary comparison.
