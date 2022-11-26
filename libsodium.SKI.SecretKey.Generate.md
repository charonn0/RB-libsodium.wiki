# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey).Generate

## Method Signature
```realbasic
 Shared Function Generate() As libsodium.SKI.SecretKey
```

## Return value
An instance of [SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey) containing the newly generated key, or `Nil` on error.

## Remarks
Randomly generates a new `SecretKey`.

## Example
```vbnet
 Dim sk As libsodium.SKI.SecretKey = libsodium.SKI.SecretKey.Generate()
```