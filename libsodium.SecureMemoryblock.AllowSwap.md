# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).AllowSwap

## Property declaration
```realbasic
 Dim AllowSwap As Boolean = True
```

## Remarks
Gets and sets the whether the operating system may swap-out the pages containing the SecureMemoryBlock. This is a suggestion, not a command, and the OS is free to ignore it. Setting this to `False` may improve security by preventing sensitive memory pages from being written to disk. The default is `True`, which means the pages are subject to swapping at any time.