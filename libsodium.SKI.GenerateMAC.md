# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).GenerateMAC

## Method Signature
```realbasic
 Protected Function GenerateMAC(Message As MemoryBlock, Key As libsodium.SKI.SecretKey, Exportable As Boolean = False) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Message|MemoryBlock|The data to be authenticated.|
|Key|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)|The secret key.|
|Exportable|Boolean|Optional. If `True` then the return value is encoded in a text-based export format; otherwise the raw binary MAC is returned.|

## Return value
The message authentication code. On error returns `Nil`.

## Remarks
Generates a HMAC-SHA512256 authentication code for the `Message` using the the specified `SecretKey`.

## See also
* [VerifyMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.VerifyMAC)
* [Secret key authentication](https://download.libsodium.org/doc/secret-key_cryptography/secret-key_authentication.html) in the libsodium documentation.