# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).StrComp

## Method Signature
```realbasic
 Protected Function StrComp(String1 As String, String2 As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|String1|String|The left side of the comparison.|
|String2|String|The right side of the comparison.|

## Return value
This method returns `True` if the strings are identical.

## Remarks
Performs a constant-time binary comparison of the strings

## See also
* [`sodium_memcmp`](https://download.libsodium.org/doc/helpers/#constant-time-test-for-equality) in the libsodium documentation.