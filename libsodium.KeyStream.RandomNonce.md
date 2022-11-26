# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[KeyStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream).RandomNonce

## Method Signature
```realbasic
  Shared Function RandomNonce(Type As libsodium.KeyStream.StreamType = libsodium.KeyStream.StreamType.XSalsa20) As MemoryBlock
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Type|[StreamType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream.StreamType)|Optional. The cipher being used. If not specified then `XSalsa20` is used.|

## Return value
Unpredictable bytes that are suitable to be used as a Nonce with [KeyStream.Process](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream.Process) and [KeyStream.DeriveKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.KeyStream.DeriveKey)