# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).GenerateMAC

##Method Signature
```vbnet
 Protected Function GenerateMAC(Message As MemoryBlock, Key As libsodium.SKI.SecretKey) As MemoryBlock
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Message|MemoryBlock|The data to be authenticated.|
|Key|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)|The secret key.|

##Return value
The message authentication code. On error returns `Nil`.

##Remarks
Digitally signs the `Message` using the private half of the specified Ed25519 key pair. By default, the message and signature are returned concatenated. To get the signature only specify the `Detatched` parameter.

##See also
* [VerifyMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.VerifyMAC)
* [Secret key authentication](https://download.libsodium.org/doc/secret-key_cryptography/secret-key_authentication.html) in the libsodium documentation.