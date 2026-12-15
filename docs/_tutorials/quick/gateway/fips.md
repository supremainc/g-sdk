---
permalink: /gateway/fips/
title: "Gateways: FIPS 140-3 Mode"
---

## Overview

[+ 1.10.0] The device gateway and the master gateway start in FIPS 140-3 mode. In this mode the TLS sessions of the gateway use a FIPS 140-3 validated cryptographic module only: the Go Cryptographic Module v1.26.0 (CMVP certificate #5581), which is built into the gateway executable. There is nothing to install and nothing to configure.

```text
scope      one gateway process: every TLS session of it - the device SSL port, the gRPC port and
           the link between the device gateway and the master gateway. Not one device or one connection.
default    on
switch     the environment variable GODEBUG=fips140=off, read when the gateway starts
exception  device_gateway_386.exe (32-bit Windows) has no FIPS 140-3 mode and runs in the normal mode
```

The statement is about the module the TLS sessions use. It is not a certification of G-SDK, of the gateways or of a system built with them. The communication of the master gateway with the license server (activation, deactivation and the license check) is done by the license library and is outside this statement.
{: .notice--info}

FIPS 140-3 mode is stricter than the normal mode in four points, described in [What differs](#what-differs). For most installations nothing changes. A device whose firmware uses an old TLS library cannot connect over SSL in FIPS 140-3 mode: check [Device compatibility](#device-compatibility) before upgrading an installation that uses SSL connections. Connections without SSL are not affected.
{: .notice--warning}

## Checking the mode

The __-v__ option prints the mode under the version, and the gateway writes the same line to its log when it starts.

```
device_gateway -v

G-SDK Device Gateway V1.10.0 2026-12-31_10:00:00 (0123456789ab)
FIPS 140-3 mode: on (Go Cryptographic Module v1.26.0)
```

| Line | Meaning |
| ---- | ------- |
| FIPS 140-3 mode: on (Go Cryptographic Module v1.26.0) | The default. The TLS sessions use the module. |
| FIPS 140-3 mode: off (Go Cryptographic Module v1.26.0 is built in; switched off with GODEBUG=fips140=off) | The gateway was started in the normal mode with the environment variable. |
| FIPS 140-3 mode: off (not available in this build) | device_gateway_386.exe. |

A client application reads the mode with [Admin.GetInfo]({{'/api/admin/' | relative_url}}#getinfo): __fipsMode__ tells whether the mode is on, and __fipsModuleVersion__ is the module built into the gateway. Each gateway answers for itself, so a client connected to a master gateway reads the mode of the master gateway.

The module checks its own code every time the gateway starts. If the check fails, the gateway stops with an error. It does not fall back to the normal mode.

## Switching to the normal mode

Set the environment variable __GODEBUG__ to __fips140=off__ for the gateway process, then start the gateway. The mode is fixed when the process starts: to change it, restart the gateway.

```
# Windows (Command Prompt)
set GODEBUG=fips140=off
device_gateway_x64.exe

# Windows (PowerShell)
$env:GODEBUG = "fips140=off"
.\device_gateway_x64.exe

# Linux, macOS
GODEBUG=fips140=off ./device_gateway_linux_x64
```

When the gateway runs as a service, set the variable for that service only rather than for the whole system.

| Platform | Where |
| -------- | ----- |
| Linux (systemd) | `Environment=GODEBUG=fips140=off` in the `[Service]` section of the unit file |
| Windows service | the multi-string value `Environment` under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\<service name>`, with the line `GODEBUG=fips140=off` |
| macOS (launchd) | the `EnvironmentVariables` dictionary of the property list |

There is no entry for the mode in [the configuration file]({{'/gateway/config/' | relative_url}}): the mode is fixed before the gateway reads the file. If __GODEBUG__ already holds other settings, separate them with commas.

The mode belongs to the gateway, not to a device. An installation that has both devices that connect in FIPS 140-3 mode and devices that do not runs the gateway in the normal mode.
{: .notice--warning}

## What differs

The TLS policy of the gateways is the same in both modes except for the rows in bold.

| | Normal mode | FIPS 140-3 mode |
| --- | --- | --- |
| TLS version | TLS 1.2, TLS 1.3 | TLS 1.2, TLS 1.3 |
| Cipher suites of the device SSL port, TLS 1.2 | ECDHE with AES-GCM | ECDHE with AES-GCM |
| **Extended master secret, TLS 1.2** | used when the peer offers it | **required** |
| **Cipher suites, TLS 1.3** | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 | **AES-128-GCM, AES-256-GCM** |
| **Key exchange groups** | X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024, X25519, P-256, P-384, P-521 | **the same without X25519 by itself** |
| **Certificates the gateway verifies** | verified against the root CA | **verified against the root CA, and every certificate of the chain has an RSA key of 2048 bits or more or an ECDSA key on P-256, P-384 or P-521.** See [Certificates verified by the gateway](#certificates-verified-by-the-gateway) |
| Server certificate | see [Server certificate](#server-certificate) | the same |

* A peer that offers none of what a mode allows is refused during the TLS handshake. A peer that also offers something the mode allows connects, with that.
* X25519 remains available in FIPS 140-3 mode as part of the group X25519MLKEM768.
* The certificates and the private keys are the same files in both modes. The certificates created with the options of the gateways work in both: nothing has to be converted or reissued to change the mode.

## Server certificate

[+ 1.10.0] The gateways check the server certificate before they serve TLS with it, in both modes.

* An RSA key has 2048 bits or more. An ECDSA key is accepted.
* The certificate is not signed with SHA-1 or MD5.

The rule applies to the __server_cert__ file, including the intermediate certificates the file may hold. The signature of a self-signed certificate is not looked at, and the root CA file is not checked. With a certificate that does not meet the rule the gateway does not start and logs the reason:

```
The server certificate of the gateway is not accepted: the server certificate (CN=gateway.supremainc.com) is signed with SHA1-RSA: SHA-1 and MD5 signatures are not accepted
```

The certificates created with the __-c__ and __-cs__ options (RSA 2048 bits, SHA-256) meet the rule. If you imported your own certificates, check them before upgrading:

```
openssl x509 -in server.crt -noout -text | grep -E "Signature Algorithm|Public-Key"
```

## Certificates verified by the gateway

In FIPS 140-3 mode a gateway accepts the certificate of its peer only when every certificate of the chain, the root CA included, has an RSA key of 2048 bits or more or an ECDSA key on P-256, P-384 or P-521. The normal mode has no such rule. The rule concerns the two connections in which a gateway verifies a certificate, both of the master gateway:

| Gateway in FIPS 140-3 mode | Certificates it verifies | Root CA |
| --- | --- | --- |
| Master gateway | the administrator, tenant and gateway certificates that the client applications and the device gateways log in with | __ca_cert__ of the master gateway |
| Device gateway connected to a master gateway | the server certificate of the master gateway | __master_ca_cert__ of the device gateway |

A device gateway that is used alone verifies no certificate: the devices and the client applications verify the gateway.

The certificates created with the __-c__, __-cs__, __-ct__ and __-cg__ options have RSA keys of 2048 bits and meet the rule. With an imported root CA that has a shorter key, the gateway logs a warning when it starts and its peers are refused during the TLS handshake:

```
[WARN] The root CA certificate (ca.crt): certificate #1 (CN=Example Root CA) has an RSA key of 1024 bits. In FIPS 140-3 mode every certificate of a chain the gateway verifies, the root CA included, needs an RSA key of 2048 bits or more or an ECDSA key on P-256, P-384 or P-521, ...
```

Replace the root CA and the certificates issued by it, or run the gateway in the normal mode.

## Device compatibility

Whether a device connects over SSL depends on the mode of the gateway and on the TLS library of the device firmware. Connections without SSL do not depend on the mode. The firmware information is as of December 2026.

### By TLS library of the firmware

| TLS library of the firmware | TLS version of the session | Normal mode | FIPS 140-3 mode (default) | ML-KEM key exchange |
| --- | --- | --- | --- | --- |
| OpenSSL 1.0.1, 1.0.2 | TLS 1.2 | Connects | **Does not connect** | No |
| OpenSSL 1.1.0 | TLS 1.2 | Connects | Connects | No |
| OpenSSL 1.1.1, 3.0 | TLS 1.3 | Connects | Connects | No |
| OpenSSL 3.5 | TLS 1.3 | Connects | Connects | Yes |

* OpenSSL 1.0.1 and 1.0.2 do not have the TLS extended master secret extension, which FIPS 140-3 mode requires for TLS 1.2. No setting of the gateway and no certificate changes that: such a device needs a firmware with a newer TLS library, or a gateway in the normal mode.
* A device that is refused appears in the log of the device gateway with its address and the reason:

  ```
  [ERRO] TLS handshake failed: tls: FIPS 140-3 requires the use of Extended Master Secret
  [WARN] Device at 192.168.0.110:51324: The gateway runs in FIPS 140-3 mode, which needs the extended master secret in a TLS 1.2 session, and the TLS library of this device does not offer it. ...
  ```

* _ML-KEM key exchange_ is the post-quantum key exchange of TLS 1.3: ML-KEM (FIPS 203) combined with X25519, the group X25519MLKEM768. The gateway and the device use it when both have it. There is no setting for it and it is the same in both modes. "No" is not a connection failure: with such a device the session uses the elliptic curve key exchange (ECDHE), in FIPS 140-3 mode over a NIST curve (P-256 or P-384) instead of X25519.
* The log of the device gateway has one line per SSL connection with what was negotiated: `TLS session` with the fields __tls__, __cipher__ and __group__.

### By model

| Model | Firmware version | TLS library of the firmware | FIPS provider of the firmware | TLS version | Normal mode | FIPS 140-3 mode | ML-KEM key exchange |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BioStation 2 | V1.10.0 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| BioStation A2 | V1.0.0 or later | OpenSSL 1.0.1e | - | TLS 1.2 | Connects | **Does not connect** | No |
| BioStation L2 | earlier than V1.6.1 | OpenSSL 1.0.1p | - | TLS 1.2 | Connects | **Does not connect** | No |
| | V1.6.1 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| BioEntry W2 | earlier than V1.6.3 | OpenSSL 1.0.1p | - | TLS 1.2 | Connects | **Does not connect** | No |
| | V1.6.3 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| FaceStation 2 | V1.0.0 or later | OpenSSL 1.0.1j | - | TLS 1.2 | Connects | **Does not connect** | No |
| CoreStation 40 | earlier than V1.4.2 | OpenSSL 1.0.2k | - | TLS 1.2 | Connects | **Does not connect** | No |
| | V1.4.2 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| BioEntry P2 | earlier than V1.4.1 | OpenSSL 1.0.2k | - | TLS 1.2 | Connects | **Does not connect** | No |
| | V1.4.1 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| XPass 2 | earlier than V1.2.3 | OpenSSL 1.0.2 | - | TLS 1.2 | Connects | **Does not connect** | No |
| | V1.2.3 or later | OpenSSL 1.1.1i | - | TLS 1.3 | Connects | Connects | No |
| BioLite N2 | V1.4.0 or later | OpenSSL 1.1.1g | - | TLS 1.3 | Connects | Connects | No |
| FaceLite | V1.3.0 or later | OpenSSL 1.1.1g | - | TLS 1.3 | Connects | Connects | No |
| X-Station 2 | V1.0.0 or later | OpenSSL 1.1.0 | - | TLS 1.2 | Connects | Connects | No |
| FaceStation F2 | V1.0.0 or later | BoringSSL | - | TBD | Connects | TBD | TBD |
| BioStation 3 | earlier than V1.6.0 | OpenSSL 1.1.1h | - | TLS 1.3 | Connects | Connects | No |
| | V1.6.0 or later | OpenSSL 3.5.9 | 3.5.9 | TLS 1.3 | Connects | Connects | Yes |
| BioStation 2a | V1.0.0 or later | OpenSSL 3.0.10 | - | TLS 1.3 | Connects | Connects | No |
| BioEntry W3 | all | OpenSSL 3.0.10 | - | TLS 1.3 | Connects | Connects | No |
| CoreStation 20, Door Interface 24 | all | OpenSSL 3.0.10 | - | TLS 1.3 | Connects | Connects | No |
| BioStation 3 Max | earlier than V1.2.0 | OpenSSL 3.5.0 | - | TLS 1.3 | Connects | Connects | Yes |
| | V1.2.0 or later | OpenSSL 3.5.9 | 3.5.9 | TLS 1.3 | Connects | Connects | Yes |
| XPass Q2 | all | OpenSSL 3.5.0 | - | TLS 1.3 | Connects | Connects | Yes |
| XPass 2 (V2) | all | OpenSSL 3.5.6 | 3.1.2 | TLS 1.3 | Connects | Connects | TBD |

* _FIPS provider of the firmware_ is the OpenSSL FIPS provider that the firmware contains, with its version. "-" means that the firmware has none. The column is independent of the mode of the gateway: a device needs no FIPS provider to connect to a gateway in FIPS 140-3 mode, it needs a TLS library with the extended master secret extension (first table). The column makes no statement about the cryptographic module of the device.
* BioEntry R2 and XPass D2 are not in the table. They are readers that work behind a device and have no SSL connection to the gateway.
* A firmware version that is not listed for a model is not covered by this table.
* The _Connects_ / _Does not connect_ cells and the ML-KEM column are derived from the TLS library of the firmware by the rule of the first table. The rule itself was measured with a TLS test client against the gateway: without the extended master secret a TLS 1.2 session is refused in FIPS 140-3 mode and accepted in the normal mode; TLS 1.2 with the extension and TLS 1.3 are accepted in both; a client with the defaults of OpenSSL 3.5 uses X25519MLKEM768 in both. The table is updated as the models are measured with the devices.

## Client SDKs

The client SDKs connect to the gRPC port of the gateways with the TLS library of their own language runtime. The mode of the gateway asks nothing new of them: every supported runtime offers TLS 1.2 or later with ECDHE, AES-GCM, the NIST curve P-256 and the extended master secret. The client SDKs themselves have no FIPS 140-3 mode setting; which cryptographic module a client application uses is a property of its runtime.

## Platforms

| Executable | FIPS 140-3 mode |
| ---------- | --------------- |
| device_gateway_x64.exe | default |
| device_gateway_386.exe | **not available**, normal mode only |
| device_gateway_linux_x64, device_gateway_linux_386, device_gateway_linux_arm64, device_gateway_linux_armv7 | default |
| device_gateway_macOS_x64, device_gateway_macOS_arm64 | default |
| master_gateway_x64.exe, master_gateway_linux_x64, master_gateway_macOS_arm64 | default |

The Go Cryptographic Module has no FIPS 140-3 mode for 32-bit Windows. Use the 64-bit device gateway where the mode is required. The operating environments the module was tested in are listed in its certificate.
