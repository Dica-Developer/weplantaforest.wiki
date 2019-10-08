* `cd iplantatree`
* `cp keystore.p12 keystore.p12.bak`
* `openssl  --help pkcs12 -export -inkey /etc/ssl/private/www.iplantatree.org.key -in /etc/ssl/www.iplantatree.org.crt.pem  -out certificate.pfx`
* `keytool -changealias -alias 1 -destalias tomcat -keystore certificate.pfx`
* `cp certificate.pfx keystore.p12`

Use the same password like from the old store or change the application to use the new password.