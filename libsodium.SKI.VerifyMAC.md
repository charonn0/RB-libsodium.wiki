# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).VerifyMAC

## Method Signature
```realbasic
 Protected Function VerifyMAC(MAC As MemoryBlock, Message As MemoryBlock, Key As libsodium.SKI.SecretKey) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|MAC|MemoryBlock|The authentication code.|
|Message|MemoryBlock|The data to be authenticated.|
|Key|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)|The secret key.|

## Return value
Returns `True` if the `Message` is authentic.

## Remarks
Verifies the `Message` using the specified HMAC-SHA512256 authentication code. 

## See also
* [GenerateMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.GenerateMAC)
* [Secret key authentication](https://download.libsodium.org/doc/secret-key_cryptography/secret-key_authentication.html) in the libsodium documentation.