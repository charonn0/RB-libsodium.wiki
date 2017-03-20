# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream).Constructor

## Method Signatures
```vbnet
 Sub Constructor()
 Sub Constructor(FromPassword As libsodium.Password, Optional Salt As MemoryBlock, Limits As libsodium.ResourceLimits = libsodium.ResourceLimits.Interactive, HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2)
 Sub Constructor(KeyData As libsodium.PKI.ForeignKey)
```

## Parameters
#### `Constructor(libsodium.Password, MemoryBlock, libsodium.ResourceLimits, Int32)`
|Name|Type|Comment|
|----|----|-------|
|FromPassword|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|The password from which to derive a key.|
|Salt|MemoryBlock|Optional. A random salt for the key derivation algorithm.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|Optional. A member of the ResourceLimits enumeration.|
|HashAlgorithm|Int32|Optional. The key derivation algorithm to use (ALG_ARGON2 or ALG_SCRYPT).|

#### `Constructor(libsodium.PKI.ForeignKey)`
|Name|Type|Comment|
|----|----|-------|
|KeyData|ForeignKey|The public half of an encryption or signing key pair to use as the key.|

## Remarks
Generates a new random key stream, or derives one from a [password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) or from the public half of a key pair.

If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.
