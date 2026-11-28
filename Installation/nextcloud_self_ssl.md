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

- Save [this conf file](#CA_ROOT-CONFIG) (exemple for Self Signed). save as ca_root.conf
- Generate the root key
  We use 2048 bits, as it's meant for dev purposes

```bash
openssl genrsa -aes256 -out private/ca.key.pem 2048
```

- Generate the root cert

```bash
openssl req -config ca_root.conf \ 
-key /srv/certs/private/rimshotCA.key \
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

- Save [this config](#CA_INTER-CONF)as ca_inter.conf in /srv/intermediate/<br>
  It largely ressembles the ca_root.conf, with differences in dir, pathlen:0, different sign policies
- Generate the intermediate key

```
openssl genrsa -aes256 -out private/Rimshot_Tls.key.pem 2048
```

- Create a CSR (certifivate signing request) **Make sure to specify intermediate/ca_inter.conf**

```bash
openssl req -config /srv/intermediate/ca_inter.conf -new -sha256 \
    -key /srv/intermediate/private/rimshot_tls.key.pem \
    -out /srv/intermediate/csr/Rimshot_Tls.csr.pem
```

- Create the intermediate certificate **Make sure to specify certs/ca_root.conf**

```bash
openssl ca -config /srv/certs/ca_root.conf -extensions v3_intermediate_ca \
-days 3650 -notext -md sha256 -in /srv/intermediate/csr/Rimshot_Tls.csr.pem \
-out /srv/intermediate/certs/Your_SigCA.cert.pem
```

- Test the new intermediate cert

```bash
openssl x509 -noout -text -in /srv/certs/intermediate/certs/Your_SigCA.cert.pem
```

- Verify the intermediate cert Should return ok

```bash
openssl verify -CAfile /srv/certs/certs/certs/Your_RootCA_Name.cert.pem /srv/intermediate/certs/Your_SigCA.cert.pem
```

- Create a cert chain file Needed for applications to verify the signing cert against the root cert

```bash
cat /srv/intermediate/certs/Your_SigCA.cert.pem /srv/certs/certs/Your_RootCA_Name.cert.pem > /srv/intermediate/certs/Rimshot-chain.cert.pem
```

> [!NOTE]
>
> Our certificate chain file must include the root certificate because no client application knows about it yet.<br />
> A better option, particularly if you’re administrating an intranet, is to install your root certificate on every client that needs to connect. In that case, the chain file need only contain your intermediate certificate


### 3. Server | Client Key/Pair

- Save [this config](#CA_SERVER-CONF] as ca_server.conf in /srv/intermediate/<br>
  It largely resembles the ca_inter.conf. I like to keep things clean, eg one conf per server.<br>
  You could also create a server_conf in /srv/ if you like to keeps thing separated
- Generate the server/user key

```
openssl genrsa -out private/testcloud.key.pem 2048
```

- Create a CSR (Certificate Signing Request) **Make sure to specify intermediate/ca_server.conf**

```bash
openssl req -config /srv/intermediate/ca_server.conf -new -sha256 \
    -key /srv/intermediate/private/testcloud.key.pem \
    -out /srv/intermediate/csr/testcloud_cert.csr.pem
```

- Create the server certificate **Make sure to sepecify certs/ca_server.conf**

```bash
openssl ca -config /srv/intermediate/ca_server.conf -extensions server_cert \
-days 400 -notext -md sha256 -in /srv/intermediate/csr/testcloud_cert.csr.pem \
-out /srv/intermediate/certs/testcloud.rimshot.cert.pem
```

- Test the new intermediate cert

```bash
openssl x509 -noout -text -in /srv/intermediate/certs/testcloud.rimshot.cert.pem
```

- Verify the intermediate cert Should return ok

```bash
openssl verify -CAfile /srv/intermediate/certs/Rimshot-chain.cert.pem /srv/intermediate/certs/testcloud.rimshot.cert.pem
```

---

### 4. Update your CA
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
### 5. Configs

##### CA_ROOT CONFIG
> [!CAUTION]
> Fill the blank DEFAULTS setting with your informations


```bash
[ ca ]
# `man ca`
default_ca = CA_default

[ CA_default ]
# Directory and file locations. 
dir              = /srv/certs
certs            = $dir/certs
crl_dir          = $dir/crl
new_certs_dir    = $dir/newcerts
database         = $dir/index.txt
serial           = $dir/serial
RANDFILE         = $dir/private/.rand

# The root key and root certificate.
private_key      = $dir/private/rimshotCA.key
certificate      = $dir/certs/Your_RootCA_Name.cert.pem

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

# YOUR INFORMATION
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
> Fill the blank DEFAULTS setting with your information
 
```bash
[ CA_default ]
# Directory and file locations.
dir              = /srv/intermediate
certs            = $dir/certs
crl_dir          = $dir/crl
new_certs_dir    = $dir/newcerts
database         = $dir/index.txt
serial           = $dir/serial
RANDFILE         = $dir/private/.rand

# The root key and root certificate.
private_key      = $dir/private/Rimshot_Tls_CA.key.pem
certificate      = $dir/certs/Your_SigCA.cert.pem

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

# YOUR INFORMATION
countryName_default             = 
stateOrProvinceName_default     = 
localityName_default            =
0.organizationName_default      = 
organizationalUnitName_default	= 
emailAddress_default            = 
commonName						=

[ v3_intermediate_ca ]
# Extensions for a typical intermediate CA (`man x509v3_config`).
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer
basicConstraints = critical, CA:true, pathlen:0
keyUsage = critical, digitalSignature, cRLSign, keyCertSign

```

---

##### CA_SERVER CONF
> [!CAUTION]
> Fill the blank DEFAULTS setting with your informations<br>
> Special caution to commonName


```bash
[ ca ]
# `man ca`
default_ca = CA_default

[ CA_default ]
# Directory and file locations.
dir              = /root/RSCerts/intermediate
certs            = $dir/certs
crl_dir          = $dir/crl
new_certs_dir    = $dir/newcerts
database         = $dir/index.txt
serial           = $dir/serial
RANDFILE         = $dir/private/.rand

# The root key and root certificate.
private_key      = $dir/private/rimshot_tls.key.pem
certificate      = $dir/certs/Rimshot_Tls_CA.cert.pem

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
localityName_default            = 
0.organizationName_default      = 
organizationalUnitName_default	= 
emailAddress_default            = 
commonName						= **YOUR-DOMAIN.com**

[ server_cert ]
# Extensions for server certificates (`man x509v3_config`).
basicConstraints 		= CA:FALSE
nsCertType 				= server
nsComment 				= "OpenSSL Generated Server Certificate"
subjectKeyIdentifier 	= hash
authorityKeyIdentifier  = keyid,issuer:always
keyUsage 				= critical, nonRepudiation, digitalSignature, keyEncipherment,Encipherment
extendedKeyUsage 		= serverAuth
subjectAltName 			= @alt_names

[ alt_names ]
DNS.1 = **YOUR-DOMAIN.com**
DNS.2 = * **YOUR-DOMAIN.com**
IP.1 = **YOUR-IP**
```
