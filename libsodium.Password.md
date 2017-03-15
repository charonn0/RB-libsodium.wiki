# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).Password

## Class Declaration
```vbnet
 Protected Class Password
```

## Remarks
This class provides secure storage, hashing, and comparisons for passwords. The password data is [encrypted](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.EncryptData) in [secured memory](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock) to protect against accidental disclosure. 

Do not use this class to hold actual passwords. Instead use this class to _temporarily store the user's input_, while you [verify](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash) it against a [hash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash). 

You can also use this class to [derive](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.DeriveKey) high-entropy cryptographic keys from low-entropy sources like passwords.

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Constructor)
* [DeriveKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.DeriveKey)
* [GenerateHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Operator_Convert)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.Value)
* [VerifyHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.VerifyHash)

## Shared methods
* [RandomSalt](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.RandomSalt)