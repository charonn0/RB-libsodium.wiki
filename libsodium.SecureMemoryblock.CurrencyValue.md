# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SecureMemoryblock](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SecureMemoryblock).CurrencyValue

## Method Signatures
```realbasic
 Function CurrencyValue(Offset As UInt64) As Currency
 Sub CurrencyValue(Offset As UInt64, Assigns NewCurrency As Currency)
```

## Parameters
#### `CurrencyValue(UInt64) As Currency`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to read a Currency at.|

#### `CurrencyValue(UInt64, Assigns Currency)`
|Name|Type|Comment|
|----|----|-------|
|Offset|UInt64|The offset, in bytes, to write a Currency at.|
|NewCurrency|Currency|The Currency value to write.|


## Remarks
Gets and sets the Currency at the specified offset.