# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).ResourceLimits

## Enumeration
```realbasic
 Protected Enum ResourceLimits
     Sensitive
     Moderate
     Interactive
```

## Remarks
These are the possible resource requirements for Argon2i and scrypt based hashing and key stretching.

Password hashing and key stretching are susceptible to attacks that use relatively inexpensive custom hardware. To mitigate this attack vector, derivation and hashing can be done with a variable amount of deliberate "[slowness](https://en.wikipedia.org/wiki/Memory_bound_function)" in the operation. 

The members of this enum correspond to the three main levels of slowness:

|Name|Comment|
|----|-------|
|Sensitive|The slowest and most secure option.|
|Moderate|A middle ground between secure and fast.|
|Interactive|Fastest but least secure.|

## See also
* [Password.DeriveKey](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.DeriveKey)
* [Password.GenerateHash](https://github.com/charonn0/RB-libsodium/wiki/libsodium.Password.GenerateHash)

