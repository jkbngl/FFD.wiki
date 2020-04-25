# Generate
```
keytool -genkey -v -keystore "C:\Users\Jakob Engl\<nameOfTheKeyEnterHere>.jks" -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias <aliasOfTheKeyEnterHere>
```

# Get Hash
```
keytool -exportcert -list -v -alias <aliasOfTheKeyEnterHere> -keystore "C:\Users\Jakob Engl\<nameOfTheKeyEnterHere>.jks"
```

See Hash here: ![Hash ](https://imgur.com/a/rNnnCAD)
https://imgur.com/a/rNnnCAD


Default Debug Key
```
keytool -exportcert -list -v -alias androiddebugkey  -keystore "C:\Users\Jakob Engl\ffdkey.jks"
```

https://www.sslshopper.com/article-most-common-java-keytool-keystore-commands.html