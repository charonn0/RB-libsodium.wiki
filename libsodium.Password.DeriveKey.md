# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password).DeriveKey

##Method Signature
```vbnet
 Function DeriveKey(KeyLength As Int32, Salt As MemoryBlock, Limits As libsodium.ResourceLimits, HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2) As MemoryBlock
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|KeyLength|Int32|The length, in bytes, of the requested key.|
|Salt|MemoryBlock|Optional. A random salt for the key derivation algorithm.|
|Limits|ResourceLimits|Optional. A member of the ResourceLimits enumeration.|
|HashAlgorithm|Int32|Optional. Either `ALG_ARGON2` (default) or `ALG_SCRYPT`.|

##Return value
Random bytes suitable to be used as a cryptographic key of the requested size.

##Remarks
Computes a random key of the specified `KeySize` using the `Password`, `Salt`, and other parameters.