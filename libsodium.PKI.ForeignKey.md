# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[PKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI).ForeignKey

## Class Declaration
```xojo
 Protected Class ForeignKey
```

## Remarks
This class contains the public half of a PKI signature or encryption key pair. It has no relationship to the concept of the same name in database management systems.

You use this class to import other users' public keys, and to export the public halves of your keys.

## Example
This example exports the public half of an EncryptionKey:
```xojo
  Dim k As libsodium.PKI.EncryptionKey
  k = k.Generate ' random key for example
  Dim exportto As FolderItem = SpecialFolder.Desktop.Child("public_encryption_key.txt")
  
  Dim fk As New libsodium.PKI.ForeignKey(k)
  If Not fk.Export(exportto) Then
    MsgBox("Export failed!")
  End If
```

## Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Constructor)
* [Export](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Export)
* [Length](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Length)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Operator_Convert)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Value)

## Properties
* [Type As libsodium.PKI.ForeignKey.KeyType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Type)

## Shared methods
* [Import](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.Import)

## Enumerations
* [KeyType](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.ForeignKey.KeyType)

## See also
* [EncryptionKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.EncryptionKey) class
* [SigningKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.PKI.SigningKey) class