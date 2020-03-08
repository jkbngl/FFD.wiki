# Generate
```
keytool -genkey -v -keystore "C:\Users\Jakob Engl\ffdkey.jks" -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias key
```

# Get Hash
```
keytool -exportcert -list -v -alias key -keystore "C:\Users\Jakob Engl\ffdkey.jks"
```

Default Debug Key
```
keytool -exportcert -list -v -alias androiddebugkey  -keystore "C:\Users\Jakob Engl\ffdkey.jks"
```

https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html