# How to Enable HTTPS on Tomcat

### Generate Java Keystore With The Selfsigned Key

Execute the following command and enter all the required data. Make sure that keystore and key passwords are the same.

```
keytool -genkey -alias tomcat_ssl -keyalg RSA -keystore .\tomcat_keystore.jks
```

###### Result

```
Enter keystore password:
Re-enter new password:
What is your first and last name?
  [Unknown]:  Apache Tomcat
What is the name of your organizational unit?
  [Unknown]:  IT Dev
What is the name of your organization?
  [Unknown]:  Forex Club
What is the name of your City or Locality?
  [Unknown]:  Beograd
What is the name of your State or Province?
  [Unknown]:  Serbia
What is the two-letter country code for this unit?
  [Unknown]:  RS
Is CN=Apache Tomcat, OU=IT Dev, O=Forex Club, L=Beograd, ST=Serbia, C=RS correct?
  [no]:  yes

Enter key password for <tomcat_ssl>
        (RETURN if same as keystore password):
```

### Check The Generated Keystore

The next command will output some data about the keystore and list all the keys that are in it.

```
keytool -list -keystore .\tomcat_keystore.jks
```

###### Result

```
Enter keystore password:
Keystore type: JKS
Keystore provider: SUN

Your keystore contains 1 entry

tomcat_ssl, 26.10.2017., PrivateKeyEntry,
Certificate fingerprint (SHA1): FB:FE:30:3C:95:C2:38:9B:87:F7:E0:F0:8F:5F:3E:C2:A4:7C:9C:D0
```

### Tomcat Configuration

Put the following connector in the Tomcat configuration file `server.xml`.

``` xml
<Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
		scheme="https" secure="true" clientAuth="false" sslProtocol="TLS"
		keystoreFile="C:\path\to\the\keystore\tomcat_keystore.jks"
		keystorePass="password" />
```

When Tomcat server starts up the last couple of lines in its log should look like this:

```
...
okt 26, 2017 2:53:15 PM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["http-nio-8080"]
okt 26, 2017 2:53:16 PM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["https-jsse-nio-8443"]
okt 26, 2017 2:53:16 PM org.apache.coyote.AbstractProtocol start
INFO: Starting ProtocolHandler ["ajp-nio-8009"]
okt 26, 2017 2:53:16 PM org.apache.catalina.startup.Catalina start
INFO: Server startup in 15108 ms
```