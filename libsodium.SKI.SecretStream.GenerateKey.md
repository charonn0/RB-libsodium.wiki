# [libsodium](https://github.com/charonn0/RB-libsodium/wiki/libsodium).[SKI](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI).[SecretStream](https://github.com/charonn0/RB-libsodium/wiki/libsodium.SKI.SecretStream).GenerateKey

## Method Signature
```realbasic
 Shared Function GenerateKey() As libsodium.SKI.SecretKey
```

## Return value
An unpredictable key that is suitable to be used with a `SecretStream`, or `Nil` on error. 