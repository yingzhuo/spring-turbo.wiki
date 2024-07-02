## 以下脚本可以生成EC,RSA,DSA用的密钥对。


```bash
#!/usr/bin/env bash

STOREPASS="123456"
KEYPASS="123456"
TYPE="PKCS12"

keytool -genkeypair -alias rsa \
  -storepass "$STOREPASS" \
  -keyalg RSA \
  -keysize 2048 \
  -validity 36500 \
  -sigalg SHA256withRSA \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore key-store-"$STOREPASS".p12

keytool -genkeypair -alias ec \
  -storepass "$STOREPASS" \
  -keyalg EC \
  -groupname secp256r1 \
  -validity 36500 \
  -sigalg SHA256withECDSA \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore key-store-"$STOREPASS".p12

keytool -genkeypair -alias dsa \
  -storepass "$STOREPASS" \
  -keyalg DSA \
  -keysize 2048 \
  -validity 36500 \
  -sigalg SHA256withDSA \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore key-store-"$STOREPASS".p12

keytool -genseckey -alias aes \
  -storepass "$STOREPASS" \
  -keyalg AES \
  -keysize 128 \
  -validity 36500 \
  -storetype "$TYPE" \
  -keystore key-store-"$STOREPASS".p12

keytool -list \
  -keystore key-store-"$STOREPASS".p12 \
  -storepass "$STOREPASS"
```