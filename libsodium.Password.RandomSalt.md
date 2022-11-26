# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password).RandomSalt

## Method Signature
```realbasic
 Shared Function RandomSalt(HashAlgorithm As Int32 = libsodium.Password.ALG_ARGON2) As MemoryBlock
 ```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|HashAlgorithm|Int32|Optional. Either `ALG_ARGON2` (default) or `ALG_SCRYPT`.|

## Return value
Unpredicatable bytes that are suitable to be used as a salt for [Password.DeriveKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.DeriveKey)
