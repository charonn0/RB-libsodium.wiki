## Public key signatures
libsodium offers facilities to sign and verify data using the private key of one user and the public key of the other. Both users can derive the shared key using only their private key and the other user's public key; nothing secret needs to be exchanged. 

### Generate a new random key pair
```vbnet
  Dim key As libsodium.PKI.SigningKey
  key = key.Generate()
```

### Generate a new key pair key from a seed
Use the same seed to generate the same key
```vbnet
  Dim key As libsodium.PKI.SigningKey
  key = key.Generate(key.RandomSeed)
```

### Generate a new encryption key from a password (PBKDF2)
Use the same password, salt, and resource limits to generate the same key
```vbnet
  Dim passwd As New libsodium.Password("seekritpassword")
  Dim key As New libsodium.PKI.SigningKey(passwd, passwd.RandomSalt, libsodium.ResourceLimits.Interactive)
```

### Sign data
```vbnet
  Dim mykey As libsodium.PKI.SigningKey
  mykey = mykey.Generate() ' random key for example
  
  Dim sig As MemoryBlock = libsodium.PKI.SignData("Hello, world!", mykey)
```

### Verify data
```vbnet
  Dim theirkey As New libsodium.PKI.ForeignKey(libsodium.PKI.EncryptionKey.Generate) ' random for example
  Dim SignedData As MemoryBlock ' the signed message, assume valid for example
  Dim msg As MemoryBlock = libsodium.PKI.VerifyData(SignedData, theirkey)
```
