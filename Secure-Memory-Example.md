## Secure memory
libsodium offers guarded heap allocations and facilities to limit access to pages of memory.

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