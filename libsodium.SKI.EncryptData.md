# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).EncryptData

## Method Signature
```vbnet
 Protected Function EncryptData(ClearText As MemoryBlock, Key As libsodium.SKI.SecretKey, Nonce As MemoryBlock) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ClearText|MemoryBlock|The data to be encrypted.|
|Key|[SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)|The secret key.|
|Nonce|MemoryBlock|The random nonce to be used.|

## Return value
The encrypted `ClearText` prepended with a Poly1305 message authentication code, or `Nil` on error.

## Remarks
Encrypts the `ClearText` using the XSalsa20 stream cipher with a secret key and a Nonce. A Poly1305 message authentication code is prepended to the returned data, which will be validated by the DecryptData method. On error this method returns `Nil`.

## See also
* [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.DecryptData)
* [Authenticated encryption](https://download.libsodium.org/doc/secret-key_cryptography/authenticated_encryption.html) in the libsodium documentation.