1. Generate a private key using *keytool*.
```
$ keytool -genkey -v -keystore <file_name> -storepass <store_pass> -alias <key_alias> -keypass <key_pass> -keyalg RSA -validity 10
```
2. Place your key into *smalien/*.
3. Create *keystore_conf.txt* in *smalien/*.
The file should include keystore path in line 1, store_pass in line 2, and key_alias in line 3 as shown below.
```
./<file_name>
<store_pass>
<key_alias>
```