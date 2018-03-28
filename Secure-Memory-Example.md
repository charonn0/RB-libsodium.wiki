## Secure memory
libsodium offers guarded heap allocations and facilities to limit access to pages of memory. These features are exposed in the [SecureMemoryBlock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock) class.

### Allocate secure memory
```vbnet
  Dim mb As New SecureMemoryBlock(64) ' allocate 64 bytes
```

### Modify secure memory
```vbnet
  Dim mb As New SecureMemoryBlock(64) ' allocate 64 bytes
  mb.CString(0) = "Hello, world!"
```

### Read secure memory
```vbnet
  Dim mb As New SecureMemoryBlock(64) ' allocate 64 bytes
  mb.CString(0) = "Hello, world!"
  MsgBox(mb.CString(0)) ' read data
```