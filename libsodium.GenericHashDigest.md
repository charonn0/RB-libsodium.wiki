# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).GenericHashDigest

## Class Declaration
```realbasic
 Protected Class GenericHashDigest
```

## Remarks
This class computes a fixed-length fingerprint for an arbitrarily long message. Usage is similar to the built-in MD5Digest class but uses the much faster and more secure [BLAKE2b](https://www.rfc-editor.org/rfc/rfc7693.txt) algorithm. You may optionally use a secret key when hashing the data (i.e. [HMAC](https://en.wikipedia.org/wiki/HMAC)).

This class also supports keyed and un-keyed SHA256 and SHA512 digestion.

### Caution
This class is **not suitable** for password hashing or password-based key derivation. Use the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) class instead.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.Constructor)
* [Process](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.Process)
* [Reset](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.Reset)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.Value)

## Properties
* [Type As libsodium.HashType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.Type)

## Shared methods
* [RandomKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest.RandomKey)


## Example
This example computes the SHA512 hash of the string `Hello, world!`.
```realbasic
  Dim digest As New libsodium.GenericHashDigest(libsodium.HashType.SHA512)
  digest.Process("Hello, ")
  digest.Process("world!")
  Dim hash As String = digest.Value
```

## See also
* [GenericHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHash) method