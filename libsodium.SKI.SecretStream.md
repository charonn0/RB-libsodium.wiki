# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).SecretStream

## Class Declaration
```vbnet
 Protected Class SecretStream
 Implements Readable,Writeable
```

## Remarks
This class uses the XChaCha20 cipher to encrypt or decrypt a series of messages with a secret key, and uses the Poly1305 message authentication scheme to authenticate the messages and (optionally) associated unencrypted data (i.e. [AEAD](https://en.wikipedia.org/wiki/Authenticated_encryption)). Encryption, decryption, and MAC generation/validation use the same key, so it must be kept secret at all times.

## Methods
* [Close](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Close)
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Constructor)
* [DecryptionHeader](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.DecryptionHeader)
* [EOF](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.EOF)
* [ExportyDecryptionHeader](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.ExportyDecryptionHeader)
* [Flush](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Flush)
* [IsReadable](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.IsReadable)
* [IsWriteable](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.IsWriteable)
* [Read](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Read)
* [ReadError](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.ReadError)
* [Rekey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Rekey)
* [Write](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Write)
* [WriteError](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.WriteError)

## Shared methods
* [Create](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Create)
* [GenerateKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.GenerateKey)
* [Open](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Open)
