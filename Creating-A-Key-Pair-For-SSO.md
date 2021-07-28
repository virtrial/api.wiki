For our systems to authenticate your SSO request, we require the use of public-key encryption. Your sign-in tokens must be signed by a key that we then validate. Following are instructions for generating the public and private key pair on popular systems.

Using OpenSSL
```
$ openssl genrsa -out private.key 4096
$ openssl rsa -in private.key -pubout -out public.key
```

You will need to provide the content in "public.key" to us.
Using Java Keytool
Note: OpenSSL is required for the last step.
```
$ keytool -genkeypair -keystore keys.jks -keyalg RSA -keysize 4096
$ keytool -keystore keys.jks -list -rfc > public.cert
$ openssl x509 -inform pem -pubkey -in public.cert -noout > public.key
```

You will need to provide the content in "public.key" to us.

Using Windows PowerShell

The following code creates a new 2048-bit RSA key and prints out the XML structure for both the private and public key. For ease of use, you can also download a PowerShell script that will create and save the keys in files for your use.
```
$rsa = New-Object System.Security.Cryptography.RSACryptoServiceProvider -ArgumentList 2048
$rsa.toXmlString($true)
$rsa.ToXmlString($false)
```