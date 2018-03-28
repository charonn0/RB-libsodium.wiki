# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).ProtectionLevel

## Enumeration
```vbnet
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
|`ReadOnly`|Memory can be read but not modified|
|`NoAccess`|Memory can neither be read nor modified|

