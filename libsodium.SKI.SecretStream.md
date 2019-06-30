# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).SecretStream

## Class Declaration
```vbnet
 Protected Class SecretStream
 Implements Readable,Writeable
```

## Remarks
This class uses the XChaCha20 cipher to encrypt or decrypt a series of messages with a secret key, and uses the Poly1305 message authentication scheme to authenticate the messages and (optionally) associated unencrypted data (i.e. [AEAD](https://en.wikipedia.org/wiki/Authenticated_encryption)). Encryption, decryption, and authentication use the same key, so it must be kept secret at all times.

Encryption is done in blocks. When calling the `Read(Integer, TextEncoding)` and `Write(String)` methods the stream is buffered to allow arbitrary read/write requests. The other `Read` and `Write` methods perform authenticated encryption with associated data (AEAD) without buffering, meaning you must read/write exactly one block at a time.

## Example
This example encrypts a file and saves the decryption header to another file:

```vbnet
  Dim mykey As libsodium.SKI.SecretKey
  mykey = mykey.Generate ' random key for example
  
  Dim src As FolderItem = GetOpenFolderItem("")
  Dim state As FolderItem = src.Parent.Child(src.Name + ".state")
  Dim dst As FolderItem = src.Parent.Child(src.Name + ".crypt")
  
  Dim bsin As BinaryStream = BinaryStream.Open(src)
  Dim bsout As BinaryStream = BinaryStream.Create(dst)
  Dim stream As libsodium.SKI.SecretStream = libsodium.SKI.SecretStream.Create(mykey, bsout)
  
  Do Until bsin.EOF
    stream.Write(bsin.Read(1024 * 64))
  Loop
  
  Call stream.ExportDecryptionHeader(state)
  stream.Close
  bsin.Close
  bsout.Close
```

This example decrypts the file from the previous example:

```vbnet
  ' continuing from above
  bsin = BinaryStream.Open(dst)
  bsout = BinaryStream.Create(src.Parent.Child(src.Name + ".decrypted"))
  stream = libsodium.SKI.SecretStream.Open(mykey, bsin, state)
  
  Do Until stream.EOF Or stream.ReadError
    bsout.Write(stream.Read(1024 * 64))
  Loop
  
  stream.Close
  bsout.Close
  bsin.Close
```

## Methods
* [Close](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Close)
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Constructor)
* [EOF](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.EOF)
* [ExportDecryptionHeader](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.ExportDecryptionHeader)
* [Flush](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Flush)
* [IsReadable](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.IsReadable)
* [IsWriteable](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.IsWriteable)
* [Read](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Read)
* [ReadError](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.ReadError)
* [Rekey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Rekey)
* [Write](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Write)
* [WriteError](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.WriteError)

## Properties
* [BlockSize As Int32](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.BlockSize)
* [DecryptionHeader As MemoryBlock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.DecryptionHeader)

## Shared methods
* [Create](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Create)
* [GenerateKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.GenerateKey)
* [Open](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream.Open)
