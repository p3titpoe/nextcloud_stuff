## Steps to SSL Certs

> [!NOTE]
> - Programs relying on the OS Certificate Authorities (cURL...) will work
> - Browsers will see the site as properly secured

> [!TIP]
> Python requests library relies on [certifi CA's](https://requests.readthedocs.io/en/latest/user/advanced/#ca-certificates), which are basically Mozilla approved CA's.<br>
> To make requests work in both dev / test and production, point it to the CA-cert file of your OS.<br>
> 
> ["REQUESTS_CA_BUNDLE"] ='/path/to/your/ssl/ca-certs'
>
> **On Debian & derivatives**<br>
> ["REQUESTS_CA_BUNDLE"] ='/etc/ssl/certs/ca-certificates.crt'<br>
> <br>
> **On Arch & derivatives**<br>
> ["REQUESTS_CA_BUNDLE"] ='/etc/ca-certificates/extracted/tls-ca-bundle.pem'<br>

```python
# Make this import in your main.py, eg. the first loaded file
import os
os.environ["REQUESTS_CA_BUNDLE"] ='/etc/ca-certificates/extracted/tls-ca-bundle.pem'

```


### Signing Flow:

1. Root Key and cert creation
2. Intermediate CA key, cert & csr signed by root ca
3. Client / Server certs, signed by intermediate


### Directory Skels for signing CA
The root and intermediate folder must  have a specific directory skeleton for a proper cert mechanism

[dirname]<br>
├─crl/<br>
├─newcerts/<br>
├─private<br>
│ └──primary.key.pem<br>
├─serial<br>
├─root_cert.pem<br>
└─index.txt<br>


> [!NOTE]
> Serial & index.txt are managed by the cert mechanism.<br>
> Every time a cert is signed by either the intermediate or root CA, a new serial is emitted.
> index.txt holds the database to all emitted certs.<br>
> **Do not alter these files manually!**


### 1. Root Key/Pair
We will work in /srv/ to keep things simple

> [!NOTE]
> All the commands are executed as root.<br>
> If you don't have root access, prepend sudo


- Create folder Structure

```bash
mkdir /srv/certs
cd /srv/certs
mkdir certs crl newcerts private
chmod 700 private
touch index.txt
echo 1000 > serial
```

- Save [this conf file](#CA_ROOT-CONFIG) ca_root.conf in /srv/certs/<br>
- Generate the root key (write down the passw)<br>

>[!NOTE]
> We use 2048 bits, as it's meant for dev purposes.(4096 can take some time on lesser spec'd machines)
> But you can go 4096 if you like. You might need to adapt this line config files then

```bash
openssl genrsa -aes256 -out private/ca.key.pem 2048
```

- Generate the root cert

```bash
openssl req -config ca_root.conf \ 
-key /srv/certs/private/ROOTCA.key \
-new -x509 -days 7300 -sha256 -extensions v3_ca \
-out /srv/certs/Your_RootCA_Name.cert.pem
```

- Control the certificate

```
openssl x509 -noout -text -in Your_RootCA_Name.cert.pem 
```

### 2. Intermediate Key/Pair

- Create folder Structure

```bash
mkdir /srv/intemediate
cd /srv/intermediate
mkdir certs crl newcerts private
chmod 700 private
touch index.txt
echo 1000 > serial
```

- Save [this config](#CA_INTER-CONF) as ca_inter.conf in /srv/intermediate/<br>
  It largely ressembles the ca_root.conf, with differences in dir, pathlen:0, different sign policies
- Generate the intermediate key (write down the passw)

```
openssl genrsa -aes256 -out private/Your_SigCA.key.pem 2048
```

- Create a CSR (certificate signing request) **Make sure to specify intermediate/ca_inter.conf**

```bash
openssl req -config /srv/intermediate/ca_inter.conf -new -sha256 \
    -key /srv/intermediate/private/Your_SigCA.key.pem \
    -out /srv/intermediate/csr/Your_SigCA_req.csr.pem
```

- Create the intermediate certificate **Make sure to specify certs/ca_root.conf**

```bash
openssl ca -config /srv/certs/ca_root.conf -extensions v3_intermediate_ca \
-days 3650 -notext -md sha256 -in /srv/intermediate/csr/Your_SigCA_req.csr.pem \
-out /srv/intermediate/certs/Your_SigCA.cert.pem
```

- Test the new intermediate cert

```bash
openssl x509 -noout -text -in /srv/certs/intermediate/certs/Your_SigCA.cert.pem
```

- Verify the intermediate cert Should return ok

```bash
openssl verify -CAfile /srv/certs/certs/Your_RootCA_Name.cert.pem /srv/intermediate/certs/Your_SigCA.cert.pem
```

- Create a cert chain file Needed for applications to verify the signing cert against the root cert

```bash
cat /srv/intermediate/certs/Your_SigCA.cert.pem /srv/certs/certs/Your_RootCA_Name.cert.pem > /srv/intermediate/certs/Your-Chain.cert.pem
```

> [!NOTE]
>
> Our certificate chain file must include the root certificate because no client application knows about it yet.<br />
> A better option, particularly if you’re administrating an intranet, is to install your root certificate on every client that needs to connect. In that case, the chain file need only contain your intermediate certificate


### 3. Server | Client Key/Pair

- Copy ca_server.conf in /srv/intermediate/<br>
 ```bash
cp /srv/intermediate/ca_inter.conf /srv/intermediate/ca_server.conf 
```
- Change the settings like indicated in [server config](#CA_SERVER-CONF]<br>
- Generate the server/user key.<br>
  This time, no password. Otherwise, your server will ask the password on every restart.

```bash
openssl genrsa -out private/Your-Server.key.pem 2048
```

- Create a CSR (Certificate Signing Request) **Make sure to specify intermediate/ca_server.conf**

```bash
openssl req -config /srv/intermediate/ca_server.conf -new -sha256 \
    -key /srv/intermediate/private/Your-Server.key.pem \
    -out /srv/intermediate/csr/Your-Server_req.csr.pem
```

- Create the server certificate **Make sure to specify certs/ca_server.conf**

```bash
openssl ca -config /srv/intermediate/ca_server.conf -extensions server_cert \
-days 400 -notext -md sha256 -in /srv/intermediate/csr/Your-Server_req.csr.pem \
-out /srv/intermediate/certs/Your-Server.cert.pem
```

- Test the new intermediate cert

```bash
openssl x509 -noout -text -in /srv/intermediate/certs/Your-Server.cert.pem
```

- Verify the intermediate cert Should return ok

```bash
openssl verify -CAfile /srv/intermediate/certs/You-Chain.cert.pem /srv/intermediate/certs/Your-Server.cert.pem
```
---
### 4. Make your keys accessible
For the server to grab the keys, we're going to create the directory /srv/sites/<br>
Inside this, create a directory for your site, the cd into it

```bash
mkdir /srv/sites/
mkdir /srv/sites/your-site.com
cd /srv/sites/your-site.com 
```
Now, symlink the cert & key from from site, as well as the chain.crt


```bash
ln -s /srv/intermediate/certs/Your-Server.cert.pem
ln -s /srv/intermediate/private/Your-Server.key.pem
ln -s /srv/intermediate/certs/Your-Chain.cert.pem

```
SSL configs for servers should point to these symlinks
---
#### 4.1 APACHE SSL conf
```bash
 ServerName  testcloud.rimshot.lu
  ServerAdmin admin@testcloud.rimshot.lu
  ProxyPreserveHost On  
  
  DocumentRoot /var/www/nextcloud/
        
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
  
  #SSL
   SSLEngine on
   SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
   SSLCertificateFile /srv/sites/your-site.com/Your-Server.cert.pem
   SSLCertificateKeyFile /srv/sites/your-site.com/Your-Server.key.pem
   SSLCertificateChainFile /srv/sites/your-site.com/Your-Chain.cert.crt
   Header always set Strict-Transport-Security "max-age=31536000"

  <Directory /var/www/nextcloud/>
     Require all granted
     AllowOverride All
     Options FollowSymLinks MultiViews

     <IfModule mod_dav.c>
        Dav off
     </IfModule>
     SetEnv HOME /var/www/nextcloud
     SetEnv HTTP_HOME /var/www/nextcloud
     Satisfy Any 
  </Directory>
  
 # RewriteEngine On
  RewriteCond %{SERVER_NAME} =nextcloud.example.com
  RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI[END,NE,R=permanent]

```


---

### 5. Update your CA
##### Debian 
- Copy your ROOT CA file to here
```bash
cp your/cert/file.pem /usr/local/share/ca-certificates/

```
- rename it to .crt
```bash
mv /usr/local/share/ca-certificates/ROOT_CA.pem /usr/local/share/ca-certificates/ROOT_CA_.crt

```
- update the trust chain
```bash
update-ca-certificates
```
##### Arch
- Add your cert to the trust
```bash
trust anchor /path/to/your/ROOT_CA
```

- update the trust chain
```bash
update-ca-trust
```

---
### 6. Configs

##### CA_ROOT CONFIG
> [!CAUTION]
> - Replace the highlighted settings in the config file


```bash
[ ca ]
# `man ca`
default_ca = CA_default

[ CA_default ]
# Directory and file locations. 
dir              = /srv/certs **<-- SET YOUR DIR WHERE ROOT CA LIVES HERE** 
certs            = $dir/certs
crl_dir          = $dir/crl
new_certs_dir    = $dir/newcerts
database         = $dir/index.txt
serial           = $dir/serial
RANDFILE         = $dir/private/.rand

# The root key and root certificate.
private_key      = $dir/private/ROOTCA.key **<-- SET THE NAME OF YOUR ROOT CA KEY HERE** 
certificate      = $dir/certs/Your_RootCA_Name.cert.pem **<-- SET THE NAME OF YOUR ROOT CERTIFICATE HERE** 

# For certificate revocation lists.
crlnumber        = $dir/crlnumber
crl              = $dir/crl/Your_RootCA_Name.crl.pem
crl_extensions   = crl_ext
default_crl_days = 30

# SHA-1 is deprecated, so use SHA-2 instead.
default_md       = sha256
name_opt         = ca_default
cert_opt         = ca_default
default_days     = 730
preserve         = no
policy           = policy_strict

[ policy_strict ]
# The root CA should only sign intermediate certificates that match.
# See the POLICY FORMAT section of `man ca`.
countryName             = match
stateOrProvinceName     = match
organizationName        = match
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ policy_loose ]
# Allow the intermediate CA to sign a more diverse range of certificates.
# See the POLICY FORMAT section of the `ca` man page.
countryName             = optional
stateOrProvinceName     = optional
localityName            = optional
organizationName        = optional
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ req ]
# Options for the `req` tool (`man req`).
default_bits        = 2048
distinguished_name  = req_distinguished_name
string_mask         = utf8only
default_md          = sha256
x509_extensions     = v3_ca

[req_distinguished_name]
commonName                      = Common Name
countryName                     = Country Name (2 letter code)
stateOrProvinceName             = State or Province Name
localityName                    = Locality Name
0.organizationName              = Organization Name
organizationalUnitName          = Organizational Unit Name
emailAddress			= Email Address

# YOUR INFORMATION **<-- FILL OUT YOUR INFORMATIONS HERE ** 
countryName_default             = 
stateOrProvinceName_default     = 
localityName_default            = 
0.organizationName_default      = 
organizationalUnitName_default	= 
emailAddress_default            = 
commonName			= 

[ v3_ca ]
# Extensions for a typical CA (`man x509v3_config`).
basicConstraints	= critical, CA:TRUE
keyUsage		= critical, cRLSign, keyCertSign, digitalSignature
authorityKeyIdentifier	= keyid:always,issuer
subjectKeyIdentifier	= hash

[ v3_ca ]
# Extensions for a typical CA (`man x509v3_config`).
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true
keyUsage = critical, digitalSignature, cRLSign, keyCertSign

[ v3_intermediate_ca ]
# Extensions for a typical intermediate CA (`man x509v3_config`).
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true, pathlen:0
keyUsage = critical, digitalSignature, cRLSign, keyCertSign

[ usr_cert ]
# Extensions for client certificates (`man x509v3_config`).
basicConstraints = CA:FALSE
nsCertType = client, email
nsComment = "OpenSSL Generated Client Certificate"
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth, emailProtection

[ server_cert ]
# Extensions for server certificates (`man x509v3_config`).
basicConstraints = CA:FALSE
nsCertType = server
nsComment = "OpenSSL Generated Server Certificate"
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
keyUsage = critical, nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
authorityInfoAccess = OCSP;URI:http://ocsp2.example.com
#subjectAltName = @alt_names

#[ alt_names ]
#DNS.1 = example.com
#DNS.2 = www.example.com
#DNS.3 = m.example.com

[ crl_ext ]
# Extension for CRLs (`man x509v3_config`).
authorityKeyIdentifier=keyid:always

[ ocsp ]
# Extension for OCSP signing certificates (`man ocsp`).
basicConstraints = CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature
extendedKeyUsage = critical, OCSPSigning
```

---

##### CA_INTER CONF

> [!CAUTION]
> - Replace the highlighted settings in the config file
> - The commonName should be different from you root CA 
 
```bash
[ CA_default ]
# Directory and file locations.
dir              = /srv/intermediate **<-- SET YOUR DIR WHERE ROOT CA LIVES HERE**
certs            = $dir/certs
crl_dir          = $dir/crl
new_certs_dir    = $dir/newcerts
database         = $dir/index.txt
serial           = $dir/serial
RANDFILE         = $dir/private/.rand

# The root key and root certificate.
private_key      = $dir/private/Your_SigCA.key.pem **<-- SET THE NAME OF YOUR INTERMEDIATE CA KEY HERE** 
certificate      = $dir/certs/Your_SigCA.cert.pem **<-- SET THE NAME OF YOUR INTERMEDIATE CERTIFICATE HERE** 

# For certificate revocation lists.
crlnumber        = $dir/crlnumber
crl              = $dir/crl/Rimshot_Tls_CA.crl.pem
crl_extensions   = crl_ext
default_crl_days = 30

# SHA-1 is deprecated, so use SHA-2 instead.
default_md       = sha256
name_opt         = ca_default
cert_opt         = ca_default
default_days     = 730
preserve         = no
policy           = policy_loose
copy_extension	 = copy

[ policy_strict ]
# The root CA should only sign intermediate certificates that match.
# See the POLICY FORMAT section of `man ca`.
countryName             = match
stateOrProvinceName     = match
organizationName        = match
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ policy_loose ]
# Allow the intermediate CA to sign a more diverse range of certificates.
# See the POLICY FORMAT section of the `ca` man page.
countryName             = optional
stateOrProvinceName     = optional
localityName            = optional
organizationName        = optional
organizationalUnitName  = optional
commonName              = supplied
emailAddress            = optional

[ req ]
# Options for the `req` tool (`man req`).
default_bits        = 2048
distinguished_name  = req_distinguished_name
string_mask         = utf8only
default_md          = sha256
x509_extensions     = v3_intermediate_ca

[req_distinguished_name] 
commonName                      = Common Name
countryName                     = Country Name (2 letter code)
stateOrProvinceName             = State or Province Name
localityName                    = Locality Name
0.organizationName              = Organization Name
organizationalUnitName          = Organizational Unit Name
emailAddress					= Email Address

# YOUR INFORMATION **<-- FILL OUT YOUR INFORMATIONS HERE ** 
countryName_default             = 
stateOrProvinceName_default     = 
localityName_default            =
0.organizationName_default      = 
organizationalUnitName_default	= 
emailAddress_default            = 
commonName						=

[ v3_ca ]
# Extensions for a typical CA (`man x509v3_config`).
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true
keyUsage = critical, digitalSignature, cRLSign, keyCertSign

[ v3_intermediate_ca ]
# Extensions for a typical intermediate CA (`man x509v3_config`).
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true, pathlen:0
keyUsage = critical, digitalSignature, cRLSign, keyCertSign

[ usr_cert ]
# Extensions for client certificates (`man x509v3_config`).
basicConstraints = CA:FALSE
nsCertType = client, email
nsComment = "OpenSSL Generated Client Certificate"
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth, emailProtection

[ server_cert ]
# Extensions for server certificates (`man x509v3_config`).
basicConstraints = CA:FALSE
nsCertType = server
nsComment = "OpenSSL Generated Server Certificate"
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer:always
keyUsage = critical, nonRepudiation, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
#subjectAltName = @alt_names

#[ alt_names ]
#DNS.1 = example.com
#DNS.2 = www.example.com
#DNS.3 = m.example.com

[ crl_ext ]
# Extension for CRLs (`man x509v3_config`).
authorityKeyIdentifier=keyid:always

[ ocsp ]
# Extension for OCSP signing certificates (`man ocsp`).
basicConstraints = CA:FALSE
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature
extendedKeyUsage = critical, OCSPSigning


```

---

##### CA_SERVER CONF
> [!CAUTION]
> - Replace the highlighted settings  
> - Special caution to commonName, it must be your domain-name


```bash
#SNIPPET FROM COPIED ca_inter.conf
[ req ]
# Options for the `req` tool (`man req`).
default_bits        = 2048
distinguished_name  = req_distinguished_name
string_mask         = utf8only
default_md          = sha256
x509_extensions     = server_cert

[req_distinguished_name]
commonName                      = Common Name
countryName                     = Country Name (2 letter code)
stateOrProvinceName             = State or Province Name
localityName                    = Locality Name
0.organizationName              = Organization Name
organizationalUnitName          = Organizational Unit Name
emailAddress					= Email Address

# YOUR INFORMATION 
countryName_default             = 
stateOrProvinceName_default     =            
localityName_default            =             **<-- REPLACE YOUR INFORMATIONS HERE **
0.organizationName_default      = 
organizationalUnitName_default	= 
emailAddress_default            = 
commonName						= **<-- YOUR-DOMAIN.com  here**

[ server_cert ]
# Extensions for server certificates (`man x509v3_config`).
basicConstraints 		= CA:FALSE
nsCertType 				= server
nsComment 				= "OpenSSL Generated Server Certificate"
subjectKeyIdentifier 	= hash
authorityKeyIdentifier  = keyid,issuer:always
keyUsage 				= critical, nonRepudiation, digitalSignature, keyEncipherment,dataEncipherment
extendedKeyUsage 		= serverAuth
subjectAltName 			= @alt_names

[ alt_names ]
DNS.1 = **YOUR-DOMAIN.com**
DNS.2 = * **YOUR-DOMAIN.com**
IP.1 = **YOUR-IP**
```
