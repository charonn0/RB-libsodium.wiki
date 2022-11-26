# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey).Operator_Compare

## Method Signatures
```realbasic
 Function Operator_Compare(OtherKey As libsodium.PKI.ForeignKey) As Int32
 Function Operator_Compare(OtherKey As String) As Int32
```

## Parameters
#### `Operator_Compare(libsodium.PKI.ForeignKey)`

|Name|Type|Comment|
|----|----|-------|
|OtherKey|[ForeignKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey)|The ForeignKey to be compared to `Self`.|

#### `Operator_Compare(String)`

|Name|Type|Comment|
|----|----|-------|
|OtherKey|`String`|The ForeignKey to be compared to `Self`.|

## Return value
This method returns `0` if `OtherKey` and `Self` are identical.

## Remarks
This method overloads the comparison operator (`=`) allowing direct comparisons between instances of `ForeignKey` or instances of `ForeignKey` and Strings. 

The comparison operation itself is a [constant-time binary comparison](https://github.com/charonn0/RB-libsodium/wiki/libsodium.StrComp).