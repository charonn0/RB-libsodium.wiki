# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Operator_Compare

## Method Signature
```realbasic
Function Operator_Compare(OtherKey As libsodium.SKI.SecretKey) As Int32
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherKey|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)|The key to compare to `Self`.|

## Return value
This method returns `0` if `OtherKey` and `Self` are identical.

## Remarks
This method overloads the comparison operator (`=`) allowing direct comparisons between instances of `SecretKey`. 

The comparison operation itself is a [constant-time binary comparison](https://github.com/charonn0/RB-libsodium/wiki/libsodium.StrComp) of the key data.

If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.
