# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey).Constructor

## Method Signatures
```realbasic
 Sub Constructor(PasswordData As libsodium.Password, Optional Salt As MemoryBlock, Limits As libsodium.ResourceLimits = libsodium.ResourceLimits.Interactive, HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2)
 Sub Constructor(FromSigningKey As libsodium.PKI.SigningKey)
 Sub Constructor(StreamData As libsodium.KeyStream, Optional Nonce As MemoryBlock)
```

## Parameters
#### `Constructor(libsodium.Password, MemoryBlock, libsodium.ResourceLimits, Int32)`

|Name|Type|Comment|
|----|----|-------|
|PasswordData|[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)|The password from which to derive a keypair.|
|Salt|MemoryBlock|Optional. A random salt for the key derivation algorithm.|
|Limits|[ResourceLimits](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ResourceLimits)|Optional. A member of the ResourceLimits enumeration.|
|HashAlgorithm|Int32|Optional. Either `ALG_ARGON2` (default) or `ALG_SCRYPT`.|

#### `Constructor(libsodium.PKI.SigningKey)`

|Name|Type|Comment|
|----|----|-------|
|FromSigningKey|SigningKey|An Ed25519 signing key pair to convert into a curve25519 encryption key pair.|

#### `Constructor(libsodium.KeyStream, MemoryBlock)`

|Name|Type|Comment|
|----|----|-------|
|StreamData|[KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream)|The key stream from which to derive a keypair.|
|Nonce|MemoryBlock|Optional. A random nonce for the key derivation algorithm.|

## Remarks
Generates a key pair by deriving it from a [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) or [KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream), or by converting an existing [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).

If libsodium is not available at runtime, a `PlatformNotSupportedException` will be raised.

## See also
* [ed25519 to curve25519 conversion](https://download.libsodium.org/doc/advanced/ed25519-curve25519.html) in the libsodium documentation.