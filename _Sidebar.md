## [Overview](https://github.com/charonn0/RB-libsodium/wiki)
* [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium) module 
  * Classes
    * [GenericHashDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.GenericHashDigest)
    * [Password](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password)
    * [SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock)
  * [PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI) submodule (Public Key Crypto)
    * Methods
      * [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.DecryptData)
      * [EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptData)
      * [SealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SealData)
      * [SignData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SignData)
      * [UnsealData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.UnsealData)
      * [VerifyData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.VerifyData)
    * Classes
      * [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey)
      * [PublicKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey)
      * [SharedSecret](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SharedSecret)
      * [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey)
      * [SigningDigest](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningDigest)
  * [SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI) submodule (Secret Key Crypto)
    * Methods
      * [DecryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.DecryptData)
      * [EncryptData](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.EncryptData)
      * [GenerateMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.GenerateMAC)
      * [VerifyMAC](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.VerifyMAC)
    * Classes
      * [KeyContainer](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer)
      * [SecretKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretKey)
      * [SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream)
----
* [FAQ](https://github.com/charonn0/RB-libsodium/wiki/FAQ)
* [Examples](https://github.com/charonn0/RB-libsodium/wiki/Examples)
  * [Secure memory](https://github.com/charonn0/RB-libsodium/wiki/Secure-Memory-Example)
  * [Password hashing](https://github.com/charonn0/RB-libsodium/wiki/Password-Example#generate-a-hash)
  * [Generic hashing](https://github.com/charonn0/RB-libsodium/wiki/Generic-Hash-Example)
  * [Encrypting streams or files](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream#example)
    * [...with gzip compression](https://github.com/charonn0/RB-libsodium/wiki/Compressed-SecretStream-Example)
    * [Password protected file example](https://github.com/charonn0/RB-libsodium/wiki/Examples#putting-it-all-together)
  * PKI
    * Encryption
      * [Generate a key pair](https://github.com/charonn0/RB-libsodium/wiki/PKI-Encryption-Examples#generate-a-new-random-encryption-key)
      * [Derive a key pair from a password](https://github.com/charonn0/RB-libsodium/wiki/PKI-Encryption-Examples#generate-a-new-encryption-key-from-a-password-pbkdf2)
      * [Encrypt data](https://github.com/charonn0/RB-libsodium/wiki/PKI-Encryption-Examples#encrypt-data)
      * [Decrypt data](https://github.com/charonn0/RB-libsodium/wiki/PKI-Encryption-Examples#decrypt-data)
    * Digital signatures
      * [Generate a key pair](https://github.com/charonn0/RB-libsodium/wiki/PKI-Digital-Signature-Examples#generate-a-new-random-key-pair)
      * [Derive a key pair from a password](https://github.com/charonn0/RB-libsodium/wiki/PKI-Digital-Signature-Examples#generate-a-new-encryption-key-from-a-password-pbkdf2)
      * [Sign data](https://github.com/charonn0/RB-libsodium/wiki/PKI-Digital-Signature-Examples#sign-data)
      * [Verify data](https://github.com/charonn0/RB-libsodium/wiki/PKI-Digital-Signature-Examples#verify-data)
  * SKI
    * Encryption
      * [Generate a key](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#generate-a-new-random-key)
      * [Derive a key from a password](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#generate-a-new-key-from-a-password-pbkdf2)
      * [Encrypt data](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#encrypt-data)
      * [Decrypt data](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#decrypt-data)
    * Message authentication
      * [Generate a MAC](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#generate-and-validate-a-message-authentication-code)
      * [Verify a MAC](https://github.com/charonn0/RB-libsodium/wiki/SKI-Encryption-Examples#generate-and-validate-a-message-authentication-code)