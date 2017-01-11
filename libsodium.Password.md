# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).Password

##Class Declaration
```vbnet
 Protected Class Password
```

##Remarks
This class provides secure storage, hashing, and comparisons for passwords. The password data is [encrypted](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.EncryptData) in [secured memory](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock) to provide maximum obfuscation, but not airtight security. 

Use this class to hold the user's input, and verify against a stored hash.

##Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Constructor)
* [DeriveKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.DeriveKey)
* [GenerateHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Operator_Convert)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Value)
* [VerifyHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash)
