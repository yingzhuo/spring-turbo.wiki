## 以下脚本可以生成EC,RSA,DSA等密钥


```bash
#!/usr/bin/env bash

STOREPASS="123456"
KEYPASS="123456"
TYPE="PKCS12"
DNAME="CN=Bill Ying,OU=,O=,L=Shanghai,S=Shanghai,C=CN"

if [ "$TYPE" == "PKCS12" ]; then
    FILEEXT="p12"
elif [ "$TYPE" == "JKS" ]; then
    FILEEXT="jks"
else
    echo "不支持的KeyStore类型"
    exit 1;
fi

FILENAME="key-store-$STOREPASS.$FILEEXT"

if [ -e "$FILENAME" ]; then
  rm -rf "$FILENAME"
fi

keytool -genkeypair -alias rsa \
  -storepass "$STOREPASS" \
  -keyalg RSA \
  -keysize 2048 \
  -validity 36500 \
  -sigalg SHA256withRSA \
  -dname "$DNAME" \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore "$FILENAME"

keytool -genkeypair -alias ec \
  -storepass "$STOREPASS" \
  -keyalg EC \
  -groupname secp256r1 \
  -validity 36500 \
  -sigalg SHA256withECDSA \
  -dname "$DNAME" \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore "$FILENAME"

keytool -genkeypair -alias dsa \
  -storepass "$STOREPASS" \
  -keyalg DSA \
  -keysize 2048 \
  -validity 36500 \
  -sigalg SHA256withDSA \
  -dname "$DNAME" \
  -keypass "$KEYPASS" \
  -storetype "$TYPE" \
  -keystore "$FILENAME"

keytool -genseckey -alias aes \
  -storepass "$STOREPASS" \
  -keyalg AES \
  -keysize 128 \
  -validity 36500 \
  -dname "$DNAME" \
  -storetype "$TYPE" \
  -keystore "$FILENAME"

keytool -list \
  -keystore key-store-"$STOREPASS".$FILEEXT \
  -storepass "$STOREPASS"

exit 0
```