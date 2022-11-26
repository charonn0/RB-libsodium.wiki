## Password-based functions
Use the [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password) class to securely hash, verify, and derive cryptographic keys from password data. 

### Initialize a Password object
```realbasic
  Dim pw As libsodium.Password = "seekrit"
```

### Generate a hash
```realbasic
  Dim pw As libsodium.Password = "seekrit"
  Dim hash As String = pw.GenerateHash()
```

### Verify a hash
```realbasic
  Dim pw As libsodium.Password = "seekrit"
  Dim hash As String = pw.GenerateHash() ' the hash from (e.g.) the database, generated here for the example
  If Not pw.VerifyHash(hash) Then MsgBox("Bad password!")
```

### Generate a new [signing key pair](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) from a password
A key for use in message signatures.
```realbasic
  Dim pw As libsodium.Password = "seekrit"
  Dim key As New libsodium.PKI.SigningKey(pw, pw.RandomSalt, libsodium.ResourceLimits.Interactive)
```

### Generate a new [encryption key pair](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) from a password
A key for use in asymmetric encryption.
```realbasic
  Dim pw As libsodium.Password = "seekrit"
  Dim key As New libsodium.PKI.EncryptionKey(pw, pw.RandomSalt, libsodium.ResourceLimits.Interactive)
```

### Generate a new [secret key](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey) from a password
A key for use in symmetric encryption and message authentication.
```realbasic
  Dim pw As libsodium.Password = "seekrit"
  Dim key As New libsodium.SKI.SecretKey(pw, pw.RandomSalt, libsodium.ResourceLimits.Interactive)
```