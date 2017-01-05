##Generic hashing
libsodium provides general purpose hashing using the BLAKE2b algorithm and an optional key, or unkeyed SHA256/SHA512. These hash algorithms are not suitable for [password hashing](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash).

###BLAKE2b
This example hashes a file using un-keyed BLAKE2b:
```vbnet
  Dim f As FolderItem = GetOpenFolderItem("")
  Dim bs As BinaryStream = BinaryStream.Open(f)
  Dim h As New libsodium.GenericHashDigest()
  Do Until bs.EOF
    h.Process(bs.Read(4096))
  Loop
  MsgBox(libsodium.EncodeHex(h.Value))
```

###SHA512
This example hashes a file using SHA512:
```vbnet
  Dim f As FolderItem = GetOpenFolderItem("")
  Dim bs As BinaryStream = BinaryStream.Open(f)
  Dim h As New libsodium.GenericHashDigest(libsodium.HashType.SHA512)
  Do Until bs.EOF
    h.Process(bs.Read(4096))
  Loop
  MsgBox(libsodium.EncodeHex(h.Value))
```

###SHA256
This example hashes a file using SHA512:
```vbnet
  Dim f As FolderItem = GetOpenFolderItem("")
  Dim bs As BinaryStream = BinaryStream.Open(f)
  Dim h As New libsodium.GenericHashDigest(libsodium.HashType.SHA256)
  Do Until bs.EOF
    h.Process(bs.Read(4096))
  Loop
  MsgBox(libsodium.EncodeHex(h.Value))
```
