# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password).GenerateHash

## Method Signature
```vbnet
 Function GenerateHash(HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2, Limits As libsodium.ResourceLimits = libsodium.ResourceLimits.Interactive) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|HashAlgorithm|Int32|Optional. Either `ALG_ARGON2` (default) or `ALG_SCRYPT`.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|Optional. A member of the ResourceLimits enumeration.|

## Return value
A fixed-length hash of the password.

## Remarks
This method computes a computationally-intensive salted hash (either Argon2i or scrypt) of the password. The resulting hash value is suitable for storage (e.g. in a database). 

The salt is selected at random and is included as part of the output. As such, _calling this method with the same password will produce different output each time_. Use the [VerifyHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash) method to validate a password.

You can fine-tune how resource-intensive the hash operation is by changing the `Limits` parameter. The default is `Interactive`, which is the least intensive (i.e. suitable for interactive desktop programs.) Beware that this method may fail if the `Limits` are so intensive that the system can't or won't satisfy them.