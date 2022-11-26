# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).ProtectionLevel

## Enumeration
```realbasic
 Protected Enum ProtectionLevel
    ReadWrite
    ReadOnly
    NoAccess
```

## Remarks
These are the possible protection levels for a [SecureMemoryBlock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).

|ProtectionLevel|Comment|
|----|-------|
|`ReadWrite`|No restrictions (default)|
|`ReadOnly`|Can be read but not modified|
|`NoAccess`|Can neither be read nor modified|

