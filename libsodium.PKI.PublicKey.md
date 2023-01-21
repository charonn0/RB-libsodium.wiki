# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).PublicKey

## Class Declaration
```realbasic
 Protected Class PublicKey
```

## Remarks
This class contains the public half of a PKI signature or encryption key pair. It has no relationship to the concept of the same name in database management systems.

You use this class to import other users' public keys, and to export the public halves of your keys.

## Example
This example exports the public half of an EncryptionKey:
```realbasic
  Dim k As libsodium.PKI.EncryptionKey
  k = k.Generate ' random key for example
  Dim fk As New libsodium.PKI.PublicKey(k)
  If Not fk.Export(SpecialFolder.Desktop.Child("public_encryption_key.txt")) Then
    MsgBox("Export failed!")
  End If
```

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Export)
* [Length](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Length)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Operator_Convert)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Value)

## Properties
* [Type As libsodium.PKI.PublicKey.KeyType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Type)

## Shared methods
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.Import)

## Enumerations
* [KeyType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.PublicKey.KeyType)

## See also
* [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) class
* [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) class