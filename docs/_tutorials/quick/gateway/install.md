---
permalink: /gateway/install/
title: "Device Gateway: Installation"
---

## Download

1. Download the latest version of the device gateway from [Suprema Download Center](https://download.supremainc.com/download-center/pages/login.asp)
2. Unzip the archive file

## Create or import certificates

The device gateway uses TLS for secure communication (TLS 1.2 or TLS 1.3; see [tls.min_version]({{'/gateway/config/' | relative_url}}#tls)). When installing it for the first time, you have to create or import certificates for TLS. 

### Create new self-signed certificates

You can create self-signed certificates by running the gateway with __-c__ option as below.

```
device-gateway -c

(1) Create the Root CA
>>> Country Name (2 letter code) [US]: KR
>>> State or Province Name (full name) []: Gyeonggi
>>> Locality Name (eg, city) []: Seongnam
>>> Organization Name (eg, company) []: Suprema Inc.
>>> Organizational Unit Name (eg, section) []:
>>> CA certificate will expire after n years [10]:
(2) Create the server certificate
>>> Do you want to use the same information as root CA? [Y/n]:
>>> Common Name (e.g. server FQDN or YOUR name) []: gateway.supremainc.com
>>> More DNS names? [y/N]:
>>> More IPv4 address? [y/N]: y
>>> IPv4 Address (eg, 8.8.8.8) []: 192.168.0.2
>>> IPv4 Address (eg, 8.8.8.8) []:
>>> Server certificate will expire after n years [2]: 5
```

When you already created or imported the root CA certificate, you can create only the server certificate with __-cs__ option. 

```
device_gateway -cs

Create the server certificate
>>> Country Name (2 letter code) [US]: KR
>>> State or Province Name (full name) []: Gyeonggi
>>> Locality Name (eg, city) []: Seongnam
>>> Organization Name (eg, company) []: Suprema Inc.
>>> Organizational Unit Name (eg, section) []:
>>> Common Name (e.g. server FQDN or YOUR name) []: gateway.supremainc.com
>>> More DNS names? [y/N]:
>>> More IPv4 address? [y/N]: y
>>> IPv4 Address (eg, 8.8.8.8) []: 192.168.0.2
>>> IPv4 Address (eg, 8.8.8.8) []:
>>> Certificate will expire after n years [5]:
```

If you want to connect to the gateway at the same machine with __localhost__, you have to add __localhost__ to the DNS names.
{: .notice--warning}

### Import certificates

You can use the certificates you already have for the device gateway. You have to change the __cert__ section of [the configuration file]({{'/gateway/config/' | relative_url}}) accordingly.

[+ 1.10.0] The server certificate needs an RSA key of 2048 bits or more (or an ECDSA key) and a signature that uses neither SHA-1 nor MD5. With a certificate that does not meet this rule the gateway does not start. See [Server certificate]({{'/gateway/fips/' | relative_url}}#server-certificate).

## Modify the configuration file as needed

You can specify several options using [the configuration file]({{'/gateway/config/' | relative_url}}).  

## Run

```
device-gateway
```

[+ 1.10.0] The device gateway starts in [FIPS 140-3 mode]({{'/gateway/fips/' | relative_url}}), except the 32-bit Windows executable. To run it in the normal mode, set the environment variable __GODEBUG__ to __fips140=off__ before starting it. Check [Device compatibility]({{'/gateway/fips/' | relative_url}}#device-compatibility) before upgrading an installation that uses SSL connections.
{: .notice--warning}


### Command line options

| Option | Description |
| ------ | ----------- |
| -f     | specify the configuration file (default: ./config.json) |
| -l     | specify the log level (1: error only, 5: most verbose, 3: default ) |
| -c     | create the self-signed certificates for SSL communication | 
| -cs    | create the server certificate using the existing root CA | 
| -v     | show the version of the gateway and [+ 1.10.0] its [FIPS 140-3 mode]({{'/gateway/fips/' | relative_url}}#checking-the-mode) |
| -h     | show the command line options | 