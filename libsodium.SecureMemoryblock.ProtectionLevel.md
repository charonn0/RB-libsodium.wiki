# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).ProtectionLevel

## Property declaration
```realbasic
 Dim ProtectionLevel As libsodium.ProtectionLevel
```

## Remarks
Gets and sets the current [ProtectionLevel](https://github.com/charonn0/RB-libsodium/wiki/libsodium.ProtectionLevel) of the SecureMemoryBlock. The default is `ProtectionLevel.ReadWrite`.

## Syntax example
```realbasic
 Dim mb As New libsodium.SecureMemoryBlock(64)
 mb.ProtectionLevel = libsodium.ProtectionLevel.ReadOnly
```