# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).Argon2

##Method Signature
```vbnet
 Protected Function Argon2(InputData As MemoryBlock, InputData As MemoryBlock, Limits As libsodium.ResourceLimits = libsodium.ResourceLimits.Interactive) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|InputData|MemoryBlock|The data to be hashed.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|Optional. A member of the `ResourceLimits` enum.|

##Return value
The hash value, or `Nil` on error.

##Remarks
This method Generates an Argon2 digest of the `InputData`.

##See also
* [Password.GenerateHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash)
* [libsodium.Argon2Verify](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Argon2Verify)
