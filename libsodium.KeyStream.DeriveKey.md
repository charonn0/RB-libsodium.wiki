# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream).DeriveKey

## Method Signature
```realbasic
 Function DeriveKey(Size As Int32, Optional Nonce As MemoryBlock) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Size|Int32|The length, in bytes, of the requested key.|
|Nonce|MemoryBlock|Optional. The nonce to use; if no nonce is specified a random nonce will be used.|

## Return value
Unpredictable bytes suitable to be used as a cryptographic key of the requested size.

## Remarks
Returns the requested number of bytes from the key stream. Suitable for generating keys or other pseudo-random data.

## See also
* [XSalsa20](https://download.libsodium.org/doc/advanced/xsalsa20.html) in the libsodium documentation.