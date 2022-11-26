# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).Argon2Verify

## Method Signature
```realbasic
 Protected Function Argon2Verify(InputData As MemoryBlock, HashValue As MemoryBlock) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data that was hashed.|
|HashValue|MemoryBlock|The hash to verify.|

## Return value
Returns `True` if the `HashValue` verifies the `InputData`.

## Remarks
This method verifies an Argon2i digest.

## See also
* [Password.VerifyHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash)
* [libsodium.Argon2](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Argon2)
