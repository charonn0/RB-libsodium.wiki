# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream).Process

## Method Signature
```realbasic
 Function Process(Data As MemoryBlock, Nonce As MemoryBlock) As MemoryBlock
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|MemoryBlock|The data to be processed.|
|Nonce|MemoryBlock|The nonce to use.|

## Return value
The processed data.

## Remarks
Encrypts or decrypts the `Data` by XOR'ing it with the key stream and the `Nonce`.

## See also
* [XSalsa20](https://download.libsodium.org/doc/advanced/xsalsa20.html) in the libsodium documentation.