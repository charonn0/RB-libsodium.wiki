# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).SecureMemoryblock

## Class Declaration
```realbasic
 Protected Class SecureMemoryblock
```

## Remarks
This class provides guarded heap memory allocations and memory protection. Guarded allocations are aligned on a page boundary and surrounded by [canaries and guard pages](https://en.wikipedia.org/wiki/Buffer_overflow_protection), meaning any buffer overruns will [immediately terminate the application](https://en.wikipedia.org/wiki/Segmentation_fault). In addition, the memory can be marked as non-readable, non-writeable, and/or non-swapable.

This class should not be used for general-purpose memory allocations, but instead to protect sensitive data that has to be held in memory for extended periods of time. In general you should use this class if accidentally exposing the sensitive data is a _worse_ outcome than having the OS forcibly terminate the whole application.

## Methods
* [BooleanValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.BooleanValue)
* [ByteValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.ByteValue)
* [ColorValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.ColorValue)
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Constructor)
* [CString](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.CString)
* [CurrencyValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.CurrencyValue)
* [DoubleValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.DoubleValue)
* [IsZero](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.IsZero)
* [Int16Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Int16Value)
* [Int32Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Int32Value)
* [Int64Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Int64Value)
* [Long](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Long)
* [Operator_Compare](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Operator_Convert)
* [PString](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.PString)
* [SingleValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.SingleValue)
* [Size](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.Size)
* [StringValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.StringValue)
* [UInt16Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.UInt16Value)
* [UInt32Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.UInt32Value)
* [UInt64Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.UInt64Value)
* [UInt8Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.UInt8Value)
* [UShortValue](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.UShortValue)
* [WString](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.WString)
* [ZeroFill](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.ZeroFill)

## Properties
* [AllowSwap As Boolean](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.AllowSwap)
* [ProtectionLevel As libsodium.ProtectionLevel](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock.ProtectionLevel)