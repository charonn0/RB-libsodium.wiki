# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).[SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey).Seed

## Method Signatures
```realbasic
 Function Seed() As MemoryBlock
```

## Return value
The seed data.

## Remarks
This method extracts the seed from the private key. This is either a random seed or the one passed to [SigningKey.Generate()](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey.Generate).