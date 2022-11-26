# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer).Operator_Compare

## Method Signature
```realbasic
 Function Operator_Compare(OtherKey As libsodium.SKI.KeyContainer) As Int32
 Function Operator_Compare(OtherKey As String) As Int32
```

## Return value
Zero if the keys are equal, non-zero if they are not equal.

## Remarks
Performs a constant-time binary comparison.
