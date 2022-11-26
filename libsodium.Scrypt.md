# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).Scrypt

## Method Signature
```realbasic
 Protected Function Scrypt(InputData As MemoryBlock, Limits As libsodium.ResourceLimits = libsodium.ResourceLimits.Interactive) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data to be hashed.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|Optional. A member of the `ResourceLimits` enum.|

## Return value
The hash value, or `Nil` on error.

## Remarks
This method Generates a scrypt digest of the `InputData`.

## See also
* [Password.GenerateHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash)
* [libsodium.ScryptVerify](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ScryptVerify)
