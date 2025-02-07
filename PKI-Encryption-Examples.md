## Public key encryption
libsodium offers facilities to encrypt and decrypt data using the private key of one user and the public key of the other. Both users can derive the shared key using only their private key and the other user's public key; nothing secret needs to be exchanged. 

These examples all perform [authenticated encryption](https://en.wikipedia.org/wiki/Authenticated_encryption). That means that encrypted messages include a Message Authentication Code (MAC) that attests to the authenticity of the encrypted message, much like a [digital signature](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) except that only the recipient can verify it.

### Generate a new random encryption key
```realbasic
  Dim key As libsodium.PKI.EncryptionKey
  key = key.Generate()
```

### Generate a new encryption key from a seed
Use the same seed to generate the same key
```realbasic
  Dim key As libsodium.PKI.EncryptionKey
  key = key.Generate(key.RandomSeed)
```

### Generate a new encryption key from a password (PBKDF2)
Use the same password, salt, and resource limits to generate the same key
```realbasic
  Dim passwd As libsodium.Password = "seekritpassword"
  Dim key As New libsodium.PKI.EncryptionKey(passwd, passwd.RandomSalt, libsodium.ResourceLimits.Interactive)
```

### Export a private encryption key
```realbasic
  Dim key As libsodium.PKI.EncryptionKey
  key = key.Generate() ' random key for example
  Dim publickey As New libsodium.PKI.PublicKey(key)
  Dim exportedkey As MemoryBlock = publickey.Export()
```

### Import a private encryption key
```realbasic
  Dim importedkey As libsodium.PKI.EncryptionKey
  importedkey = libsodium.PKI.EncryptionKey.Import(exportedkey)
```

### Export a public encryption key
```realbasic
  Dim key As libsodium.PKI.EncryptionKey
  key = key.Generate() ' random key for example
  Dim publickey As New libsodium.PKI.PublicKey(key)
  Dim exportedkey As MemoryBlock = publickey.Export()
```

### Import a public encryption key
```realbasic
  Dim publickey As libsodium.PKI.PublicKey
  publickey = libsodium.PKI.PublicKey.Import(exportedkey)
```

### Encrypt data
```realbasic
  Dim mykey As libsodium.PKI.EncryptionKey
  mykey = mykey.Generate() ' random key for example
  Dim theirkey As New libsodium.PKI.PublicKey(mykey.Generate) ' the recipient's public key, random for example
  Dim nonce As MemoryBlock = mykey.RandomNonce ' must be stored/sent with the message

  Dim crypttext As MemoryBlock = libsodium.PKI.EncryptData("Hello, world!", theirkey, mykey, nonce)
```

### Decrypt data
```realbasic
  Dim mykey As libsodium.PKI.EncryptionKey
  mykey = mykey.Generate() ' random key for example
  Dim theirkey As New libsodium.PKI.PublicKey(mykey.Generate) ' the sender's public key, random for example
  Dim nonce As MemoryBlock = TheNonce ' must be the same nonce used to encrypt
  Dim EncryptedData As MemoryBlock ' the encrypted message, assume valid for example
  Dim cleartext As MemoryBlock = libsodium.PKI.DecryptData(EncryptedData, theirkey, mykey, nonce)
```

### Calculate the shared key
```realbasic
  Dim mykey As libsodium.PKI.EncryptionKey
  mykey = mykey.Generate() ' random key for example
  Dim theirkey As New libsodium.PKI.PublicKey(mykey.Generate) ' the sender's public key, random for example
  Dim sharedkey As New libsodium.PKI.SharedSecret(theirkey, mykey)
```