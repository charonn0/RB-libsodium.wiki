# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).ScryptVerify

## Method Signature
```realbasic
 Protected Function ScryptVerify(InputData As MemoryBlock, HashValue As MemoryBlock) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data that was hashed.|
|HashValue|MemoryBlock|The hash to verify.|

## Return value
Returns `True` if the `HashValue` verifies the `InputData`.

## Remarks
This method verifies a [scrypt](https://en.wikipedia.org/wiki/Scrypt) digest.

## See also
* [Password.VerifyHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash)
* [libsodium.Scrypt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Scrypt)
