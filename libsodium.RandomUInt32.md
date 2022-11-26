# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).RandomUInt32

## Method Signature
```realbasic
 Protected Function RandomUInt32(Optional UpperBound As UInt32) As UInt32
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Upperbound|UInt32|Optional. The maximum allowed value of the returned number|

## Return value
An unpredictable unsigned 32-bit integer.

## Remarks
Generates an unpredictable UInt32. If `Upperbound` is specified then the return value is in the range `0`-`Upperbound` (exclusive) with a "best effort" guarantee of a uniform distribution.

## See also
* [RandomBytes](https://github.com/charonn0/RB-libsodium/wiki/libsodium.RandomBytes)
* [Generating random data](https://download.libsodium.org/doc/generating_random_data/) in the libsodium documentation.