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

## The cryptographic module

FIPS 140-3 validates one cryptographic module at a time. There is no "FIPS version" that products share: every validated module has its own name, its own version and its own certificate number in the Cryptographic Module Validation Program (CMVP) of NIST. The certificate number is what identifies a module.

```text
module       Go Cryptographic Module
version      v1.26.0
certificate  CMVP #5581
where        built into the gateway executable (device gateway and master gateway)
```

The gateways are written in Go and their TLS sessions run on the cryptographic code of Go. A gateway contains no OpenSSL, so the version of an OpenSSL FIPS provider does not apply to it.

The version of the module is not the version of the Go toolchain the gateway is built with. The module is a frozen copy of the cryptographic code, which is what the certificate refers to: it keeps its version while the toolchain around it is updated.

To check the answer to "which module, which version":

- The list of validated modules of the CMVP shows the module name and version under certificate number 5581.
- A running gateway reports the module it uses: see [Checking the mode](#checking-the-mode).

### Device SDK and G-SDK

Device SDK and G-SDK are built on different TLS libraries, so each uses the validated module of its own library. The two module versions are not comparable with each other. Both statements are of the same kind: the TLS sessions use a validated module, and neither SDK is itself a validated module.

| | Device SDK (2.10.0 or later) | G-SDK (1.10.0 or later) |
| --- | --- | --- |
| TLS library | OpenSSL | Go standard library |
| Validated module | OpenSSL FIPS provider 3.5.9 | Go Cryptographic Module v1.26.0 |
| CMVP certificate | #5586 | #5581 |
| Where the module is | a module file of the SDK package | built into the gateway executable |
| Scope of the mode | one SDK context | one gateway process |
| Switch to the normal mode | BS2_SetSSLFipsMode | the environment variable GODEBUG=fips140=off |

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

A client application reads the mode with [Admin.GetInfo]({{'/api/admin/' | relative_url}}#getinfo): __fipsMode__ tells whether the mode is on, and __fipsModuleVersion__ is the module built into the gateway. Each gateway answers for itself: the answer is the mode of the gateway the client is connected to.

| The client is connected to | GetInfo returns the mode of |
| -------------------------- | --------------------------- |
| a device gateway | that device gateway |
| a master gateway | the master gateway. The call is not passed on to a device gateway, and it has no parameter that names one |

With a master gateway, the mode of the device gateways is read from the master gateway with [Gateway.Get]({{'/api/gateway/' | relative_url}}#get). Each device gateway reports its mode to the master gateway when it connects, and the [GatewayInfo]({{'/api/gateway/' | relative_url}}#GatewayInfo) of each device gateway of the tenant has it in __fipsMode__ and __fipsModuleVersion__:

| isConnected | fipsMode | fipsModuleVersion | The device gateway |
| ----------- | -------- | ----------------- | ------------------ |
| true | true | v1.26.0 | runs in FIPS 140-3 mode |
| true | false | v1.26.0 | has the module but was started in the normal mode |
| true | false | (empty) | has no FIPS 140-3 mode: `device_gateway_386.exe`, or a device gateway earlier than V1.10.0 |
| false | false | (empty) | is not connected: its mode is not known |

The master gateway also writes the reported mode to its log when a device gateway connects:

```
[INFO] Gateway gateway1 of tenant1 is connected: FIPS 140-3 mode on (Go Cryptographic Module v1.26.0)
```

The mode of one device gateway can also be read from that device gateway itself, by connecting to it and calling __GetInfo__ there. A device gateway keeps serving its own gRPC port while it is connected to a master gateway: use the address of the device gateway, the port of __rpc_server__ in [its configuration file]({{'/gateway/config/' | relative_url}}#rpc-server) (4000 by default) and the root CA certificate of the device gateway, the way a client connects to a device gateway that has no master gateway. If the client cannot reach that port, for example because the device gateway is at another site, read the mode on the computer of the device gateway with the __-v__ option or in its log.

The module checks its own code every time the gateway starts. If the check fails, the gateway stops with an error. It does not fall back to the normal mode.

## Switching to the normal mode

The mode is set with the environment variable __GODEBUG__. A gateway that is started with __fips140=off__ in this variable runs in the normal mode. Without it the gateway runs in FIPS 140-3 mode. The device gateway and the master gateway are switched in the same way.

__GODEBUG__ is an environment variable, not an option of the gateway. It is not written after the name of the executable like __-f__ or __-l__: it is put into the environment before the gateway is started. There are two ways to do that, and both work for the device gateway and for the master gateway on Windows, Linux and macOS.

| Way | Which gateways run in the normal mode | Use it when |
| --- | ------------------------------------- | ----------- |
| [In the command line](#in-the-command-line) that starts the gateway (or in the script or the service definition) | the gateway started there | the gateways of the computer run in different modes, or for a test |
| [As a system environment variable](#as-a-system-environment-variable) | every gateway started on the computer | the computer is used for the gateways and all of them run in the same mode |

The mode belongs to the gateway, not to a device. An installation that has both devices that connect in FIPS 140-3 mode and devices that do not runs the device gateway in the normal mode.
{: .notice--warning}

### In the command line

Set the variable in the window in which the gateway is started, then start the gateway.

```
# Windows (Command Prompt)
set GODEBUG=fips140=off
device_gateway_x64.exe

# Windows (PowerShell)
$env:GODEBUG = "fips140=off"
.\device_gateway_x64.exe

# Linux
GODEBUG=fips140=off ./device_gateway_linux_x64

# macOS
GODEBUG=fips140=off ./device_gateway_macOS_arm64
```

The master gateway is started in the same way:

```
# Windows (Command Prompt)
set GODEBUG=fips140=off
master_gateway_x64.exe

# Windows (PowerShell)
$env:GODEBUG = "fips140=off"
.\master_gateway_x64.exe

# Linux
GODEBUG=fips140=off ./master_gateway_linux_x64

# macOS
GODEBUG=fips140=off ./master_gateway_macOS_arm64
```

* The options of the gateway follow the executable as usual, for example `GODEBUG=fips140=off ./device_gateway_linux_x64 -f /opt/gsdk/config.json`.
* Windows: `set` and `$env:` apply to that window, that is to every program started from it afterwards, until the window is closed. Other windows and the rest of the computer are not changed. To take the variable out of the window again: `set GODEBUG=` (Command Prompt) or `Remove-Item Env:GODEBUG` (PowerShell).
* Linux, macOS: written in front of the command on the same line, the variable applies to that one command. `export GODEBUG=fips140=off` on a line of its own applies to every program started from that shell afterwards; `unset GODEBUG` takes it out again.

When the gateway is not started by hand, the variable goes where the gateway is started:

| How the gateway is started | Where to set the variable |
| -------------------------- | ------------------------- |
| Batch file or shell script | in the script, on the line before the gateway is started (`set GODEBUG=fips140=off` or `export GODEBUG=fips140=off`) |
| Linux service (systemd) | `Environment=GODEBUG=fips140=off` in the `[Service]` section of the unit file, then `systemctl daemon-reload` and restart the service |
| Windows service | the multi-string value `Environment` under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\<service name>`, with the line `GODEBUG=fips140=off`, then restart the service |
| macOS service (launchd) | the `EnvironmentVariables` dictionary of the property list, key `GODEBUG`, value `fips140=off`, then load the service again |
| Container | the environment of the container, for example `docker run -e GODEBUG=fips140=off ...` |

### As a system environment variable

A system environment variable is given to the programs that are started on the computer afterwards, so the device gateway and the master gateway both receive it. A gateway that is already running keeps its mode until it is restarted.

**Windows**

1. Open _System Properties > Advanced > Environment Variables_. Under _System variables_ choose _New_ and enter the name `GODEBUG` and the value `fips140=off`. The same from a Command Prompt run as administrator: `setx /M GODEBUG fips140=off`.
2. Open a new command line and start the gateway. A window that was open before the change still has the old environment.
3. A gateway that runs as a Windows service receives the system variables that existed when Windows started: restart the computer.

To remove it, delete the variable in the same dialog, or run `[Environment]::SetEnvironmentVariable("GODEBUG", $null, "Machine")` in a PowerShell run as administrator. `setx` cannot delete a variable.

**Linux**

Linux has no single setting that reaches both the gateways started from a terminal and the gateways started as a service. Use the one that matches how the gateway is started, or both.

| The gateway is started | Where |
| ---------------------- | ----- |
| from a terminal or an SSH session | the line `GODEBUG=fips140=off` in `/etc/environment`. It is read when a user signs in: sign out and in again. To remove it, delete the line |
| as a service (systemd) | `Environment=GODEBUG=fips140=off` in the unit file of each gateway, as in the table above. A service does not read `/etc/environment` |

**macOS**

| The gateway is started | Where |
| ---------------------- | ----- |
| from Terminal | the line `export GODEBUG=fips140=off` in `/etc/zprofile`. It is read by every new Terminal window: open a new one. To remove it, delete the line |
| as a service (launchd) | the `EnvironmentVariables` dictionary of the property list of each gateway, as in the table above. A service does not read `/etc/zprofile` |

* If __GODEBUG__ already exists with other settings, add `fips140=off` to its list instead of replacing the value; see [The GODEBUG variable](#the-godebug-variable).
* Every Go program on the computer reads __GODEBUG__. For a program that has no FIPS 140-3 mode of its own, `fips140=off` changes nothing.
* A variable set in the command line wins over the system variable for the gateway started there.

### After the change

Check the mode: [Checking the mode](#checking-the-mode). When the gateway runs as a service, the line in its log or the answer of __Admin.GetInfo__ is the one that counts, because __-v__ in a command line shows the mode of that command line.

To go back to FIPS 140-3 mode, remove the `fips140=off` setting from where it was set and restart the gateway. Nothing else has to be undone: the certificates and the configuration file are the same in both modes.

### The GODEBUG variable

The gateways are written in Go, and __GODEBUG__ is the variable in which a Go program receives the settings of its runtime. The Go Cryptographic Module reads its mode from this variable and from nowhere else, so the gateways use it as it is: there is no option of the gateway and no entry of [the configuration file]({{'/gateway/config/' | relative_url}}) for the mode. The mode is fixed before the gateway reads its options or its configuration file.

* The variable is a list of `name=value` settings separated by commas. The setting of the mode is `fips140`. If the variable already holds other settings, add it to the list: `GODEBUG=http2debug=1,fips140=off`.
* The gateway reads the variable once, when it starts. To change the mode, change the variable and restart the gateway.
* Write the value exactly as shown, in lower case.

| GODEBUG | 64-bit gateways | device_gateway_386.exe |
| ------- | --------------- | ---------------------- |
| not set, or no `fips140` setting in it | FIPS 140-3 mode | normal mode |
| `fips140=off` | normal mode | normal mode |
| `fips140=on` | FIPS 140-3 mode, the same as not set | the gateway does not start |
| any other value, such as `fips140=OFF` or `fips140=of` | the gateway does not start | the gateway does not start |

A gateway that does not start because of the variable prints the reason and exits:

```
panic: fips140: unknown GODEBUG setting fips140=OFF
```

`device_gateway_386.exe` started with `fips140=on` prints the following:

```
panic: fips140: FIPS 140-3 mode is not supported on windows-386
```

Use __off__ only. The Go runtime knows more values of this setting, for example for diagnosis; the gateways are not tested with them.

### Device gateway and master gateway on the same computer

The two gateways are two programs. Both have the module built in, both start in FIPS 140-3 mode, and both are switched to the normal mode in the same way. Each one looks at its own environment only, so the result depends on where the variable is set.

| Where the variable is set | Device gateway | Master gateway |
| ------------------------- | -------------- | -------------- |
| nowhere | FIPS 140-3 mode | FIPS 140-3 mode |
| as a system environment variable | normal mode | normal mode |
| in one command line or script from which both are started | normal mode | normal mode |
| for the device gateway and for the master gateway, each in its own command line, script or service | normal mode | normal mode |
| for the device gateway only | normal mode | FIPS 140-3 mode |
| for the master gateway only | FIPS 140-3 mode | normal mode |

* To run both in the normal mode, the variable has to reach both gateways: the first three ways of setting it do that.
* The two gateways do not have to run in the same mode. A device gateway and a master gateway connect to each other in every combination of modes.
* The devices connect to the device gateway, so the device gateway is the one whose mode decides whether an old device connects: [Device compatibility](#device-compatibility).
* Each gateway reports its own mode. A client application connected to the master gateway reads the mode of the master gateway with __Admin.GetInfo__, and the mode of each device gateway of its tenant with __Gateway.Get__: [Checking the mode](#checking-the-mode).
* A gateway in FIPS 140-3 mode keeps its rule for the certificates it verifies, whatever the mode of the other gateway is: [Certificates verified by the gateway](#certificates-verified-by-the-gateway).

## What differs

The TLS policy of the gateways is the same in both modes except for the rows in bold.

| | Normal mode | FIPS 140-3 mode |
| --- | --- | --- |
| TLS version | TLS 1.2 and TLS 1.3, or TLS 1.3 only: [tls.min_version]({{'/gateway/config/' | relative_url}}#tls) of the configuration file | the same |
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

### A device that no longer connects after EnableSSL

[EnableSSL]({{'/api/connect/' | relative_url}}#enablessl) is sent over the connection the device has at that moment, which is usually a connection without SSL. It therefore succeeds on a device the mode refuses, too. The device then uses SSL only, the gateway refuses the TLS session, and [DisableSSL]({{'/api/connect/' | relative_url}}#disablessl) cannot be sent because there is no connection:

```
[ERRO] Cannot SSL handshake: tls: FIPS 140-3 requires the use of Extended Master Secret
[WARN] Device at 192.168.0.110:51211: The gateway runs in FIPS 140-3 mode, which needs the extended master secret in a TLS 1.2 session, and the TLS library of this device does not offer it. ...
```

Check the tables of this section before enabling SSL on a device. To get a device back that is in this state:

1. Start the device gateway in the normal mode: see [Switching to the normal mode](#switching-to-the-normal-mode).
2. Connect to the device with __useSSL__ true. It connects, because the normal mode accepts its TLS session.
3. Call [DisableSSL]({{'/api/connect/' | relative_url}}#disablessl), or keep the device on SSL and leave the gateway in the normal mode.
4. If you disabled SSL, remove the environment variable and start the gateway again: it is back in FIPS 140-3 mode and the device connects without SSL.

The same happens with [tls.min_version]({{'/gateway/config/' | relative_url}}#tls) `"1.3"` and a device without TLS 1.3. There the way back is `"1.2"` in the configuration file, in the place of step 1.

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

### With TLS 1.3 only

The lowest TLS version of a gateway is [tls.min_version]({{'/gateway/config/' | relative_url}}#tls) of its configuration file. With the default `"1.2"` the tables above apply. With `"1.3"` a device connects over SSL only when its firmware has TLS 1.3, in both modes:

| TLS library of the firmware | tls.min_version "1.2" (default) | tls.min_version "1.3" |
| --- | --- | --- |
| OpenSSL 1.0.1, 1.0.2 | as in the first table | **Does not connect** |
| OpenSSL 1.1.0 | Connects | **Does not connect** |
| OpenSSL 1.1.1, 3.0, 3.5 | Connects | Connects |

* In the table by model these are the rows whose _TLS version_ is TLS 1.2: BioStation A2, FaceStation 2, X-Station 2, and the earlier firmware versions of BioStation L2, BioEntry W2, CoreStation 40, BioEntry P2 and XPass 2.
* A device that is refused appears in the log of the device gateway with its address and the reason:

  ```
  [ERRO] TLS handshake failed: tls: client offered only unsupported versions: [303 302 301]
  [WARN] Device at 192.168.0.110:51324: The gateway accepts TLS 1.3 only (tls.min_version in its configuration file) and the TLS library of this device offers TLS 1.2 at most. ...
  ```

* The setting belongs to the gateway, not to a device: the TLS version is decided before the device says which device it is. Connections without SSL do not depend on it.
* The cells are derived from the TLS library of the firmware. The rule itself was measured with a TLS test client against the gateway: with `"1.3"` a client that offers TLS 1.2 at most is refused on the device SSL port and on the gRPC port, and a TLS 1.3 client connects, in both modes.

## Client SDKs

The client SDKs connect to the gRPC port of the gateways with the TLS library of their own language runtime. The mode of the gateway asks nothing new of them: every supported runtime offers TLS 1.2 or later with ECDHE, AES-GCM, the NIST curve P-256 and the extended master secret. The client SDKs themselves have no FIPS 140-3 mode setting; which cryptographic module a client application uses is a property of its runtime.

When [tls.min_version]({{'/gateway/config/' | relative_url}}#tls) of a gateway is `"1.3"`, a client application needs a gRPC runtime whose TLS library has TLS 1.3. The Go, Python (grpcio) and Node.js (@grpc/grpc-js) runtimes were measured against such a gateway and connect; they use TLS 1.3 with the default `"1.2"` as well. A runtime that has TLS 1.2 at most is refused during the TLS handshake with the alert _protocol version_.

## Platforms

| Executable | FIPS 140-3 mode |
| ---------- | --------------- |
| device_gateway_x64.exe | default |
| device_gateway_386.exe | **not available**, normal mode only |
| device_gateway_linux_x64, device_gateway_linux_386, device_gateway_linux_arm64, device_gateway_linux_armv7 | default |
| device_gateway_macOS_x64, device_gateway_macOS_arm64 | default |
| master_gateway_x64.exe, master_gateway_linux_x64, master_gateway_macOS_arm64 | default |

The Go Cryptographic Module has no FIPS 140-3 mode for 32-bit Windows. Use the 64-bit device gateway where the mode is required. The operating environments the module was tested in are listed in its certificate.
