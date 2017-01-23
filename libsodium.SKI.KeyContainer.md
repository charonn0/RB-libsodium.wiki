# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).KeyContainer

##Class Declaration
```vbnet
 Protected Class KeyContainer
```

##Remarks
This class provides secure containment for sensitive date held in memory, typically a cryptographic key. 

To protect the key data from overflow and underflow attacks the data is stored in a SecureMemoryBlock. This means the data resides on its own page of heap-allocated memory and is surrounded by "guard" pages. The memory is further protected by system features for marking pages as non-swappable and non-readable.

In addition, the key data is encrypted using a symmetric cipher and a randomly-generated ephemeral key.

##Methods
* [Constructor](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer.Constructor)
* [Value](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.KeyContainer.Value)
