## Password-based functions
libsodium offers facilities to securely hash, verify, and derive cryptographic keys from password data.

### Initialize a Password object
```xojo
  Dim pw As libsodium.Password = "seekrit"
```

### Generate a hash
```xojo
  Dim pw As libsodium.Password = "seekrit"
  Dim hash As String = pw.GenerateHash()
```

### Verify a hash
```xojo
  Dim pw As libsodium.Password = "seekrit"
  Dim hash As String = pw.GenerateHash() ' the hash from (e.g.) the database, generated here for the example
  If Not pw.VerifyHash(hash) Then MsgBox("Bad password!")
```