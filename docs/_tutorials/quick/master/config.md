---
permalink: /master/config/
title: "Master Gateway: Configuration"
---

## Configuration file

As default, the configuration file resides in the same folder as the executable. You can specify another configuration file with the [-f](#command-line-options) option. 

### Certificates

```json
{
  "cert": {
    "dir": "cert",
    "ca_cert": "ca.crt",
    "ca_key": "ca_key.pem",
    "server_cert": "server.crt",
    "server_key": "server_key.pem",
    "self_signed": true
  }
}
```

| Name | Description |
| -----| ----------- |
| dir  | The folder in which the certificates reside. It can be either an absolute or a relative path |
| ca_cert | The root CA certificate in PEM format |
| ca_key | The private key of the root CA in PEM format | 
| server_cert | The server certificate in PEM format. __[+ V1.10.0]__ It has to meet [the server certificate rule]({{'/gateway/fips/' | relative_url}}#server-certificate) |
| server_key | The private key of the server certificate in PEM format |

### RPC Server

```json
{
  "rpc_server": {
    "ip": "0.0.0.0",
    "port": 4010,
    "max_recv_size": 75497472
  }
}
```

| Name | Description |
| -----| ----------- |
| ip  | __[+ V1.9.2]__ The network interface the gRPC server binds to. `""` or `"0.0.0.0"` listens on all interfaces (the default), so device gateways and Client SDKs running on other hosts can connect. Set a specific NIC address or `"127.0.0.1"` to restrict which interface accepts connections. In earlier versions this value was ignored and the server always listened on all interfaces. All gRPC traffic is protected by SSL and certificate verification regardless of this setting |
| port | The port of the gRPC server. The default is 4010. Since all communication with gRPC clients use SSL, there is no separate SSL port |
| max_recv_size | The largest size of gRPC packet in bytes. If you are to use [the UpgradeFirmware API]({{'/api/device/' | relative_url}}#upgradefirmware), it should be larger than the size of the firmware file | 


### Database

The master gateway stores the tenant and gateway information on a database. 

```json
{
  "db": {
    "filename": "db/master.db",
  }
}
```

| Name | Description |
| -----| ----------- |
| filename | The name of the [Bolt](https://github.com/boltdb/bolt) database file. |


### TLS

__[+ V1.10.0]__ The lowest TLS version the master gateway accepts on its gRPC port, from the client applications and from the device gateways.

```json
{
  "tls": {
    "min_version": "1.2"
  }
}
```

| Name | Description |
| -----| ----------- |
| min_version | The lowest TLS version: `"1.2"` (the default) or `"1.3"` |

| min_version | TLS versions accepted | |
| ----------- | --------------------- | --- |
| `"1.2"` | TLS 1.2 ~ TLS 1.3 | The default, and what the earlier versions did. A session uses the highest version that both sides have |
| `"1.3"` | TLS 1.3 | A peer that offers TLS 1.2 at most is refused |

* The entry is the lower end of a range whose upper end is always TLS 1.3, the newest version of TLS. There is no entry for the upper end: the range TLS 1.2 ~ TLS 1.3 is `"1.2"`.
* TLS 1.1 and earlier are never accepted, as in the earlier versions.
* The value is read when the gateway starts and written to the log, for example `TLS minimum version: 1.2`. Restart the gateway after changing it.
* Without the __tls__ section the value is `"1.2"`. With a value other than `"1.2"` and `"1.3"` the gateway does not start and logs `The configuration file is not accepted: tls.min_version is "1.1": it has to be "1.2" or "1.3"`.
* A client application needs a gRPC runtime whose TLS library has TLS 1.3 to connect when the value is `"1.3"`; see [Client SDKs]({{'/gateway/fips/' | relative_url}}#client-sdks).
* The device gateway has [the same setting]({{'/gateway/config/' | relative_url}}#tls) in its own configuration file, which covers its device SSL port, its gRPC port and its connection to the master gateway. A device gateway and a master gateway connect with each other whatever the two values are.
* The setting is independent of [FIPS 140-3 mode]({{'/gateway/fips/' | relative_url}}): it works the same in both modes.

### Log

As default, the master gateway writes only warning and error messages. You can set the debugging level and configure the log files.

```json
{
  "log": {
    "level": 3,
    "use_file": false,
    "filename": "logs/gateway.log",
    "max_size_MB": 100,
    "max_days": 30,
    "max_backups": 100,
    "append_mode": false
  }
}
```  
{: #master_gateway_log}

| Name | Description |
| -----| ----------- |
| level | The logging level between 0 and 5. 5 is the most verbose level and 0 means no logging at all. The default level is 3 |
| use_file | If true, write the logging messages into the specified log files |
| filename | If __use_file__ is true, write the logging messages into the files starting with this filename |
| max_size_MB | The maximum size of a log file in MB. If the size of the log file exceeds this limit, a new file will be created |
| max_days | The maximum number of days to retain old log files based on the timestamp encoded in their filename. If it is 0, retain all the log files |
| max_backups | The maximum number of old log files to retain. If it is 0, retain all the log files |
| append_mode | __[+ 1.8.0]__ When __use_file__ is true, if append_mode is true, the file is opened in append mode or created if it does not exist. If this value is false, the file is always created. The default is false. |
