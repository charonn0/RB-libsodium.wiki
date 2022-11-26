# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password).DeriveKey

## Method Signature
```realbasic
 Function DeriveKey(KeyLength As Int32, Salt As MemoryBlock, Limits As libsodium.ResourceLimits, HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|KeyLength|Int32|The length, in bytes, of the requested key.|
|Salt|MemoryBlock|A [random salt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.RandomSalt) for the key derivation algorithm.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|A member of the ResourceLimits enumeration.|
|HashAlgorithm|Int32|Optional. Either `ALG_ARGON2` (default) or `ALG_SCRYPT`.|

## Return value
Unpredictable bytes suitable to be used as a cryptographic key of the requested length.

## Remarks
Computes a key of the specified `KeySize` using the `Password`, `Salt`, `Limits`, and `HashAlgorithm`.

## See also
* [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) on Wikipedia