---
permalink: /gateway/config/
title: "Device Gateway: Configuration"
---

## Configuration file

As default, the configuration file resides in the same folder as the executable. You can specify another configuration file with the [-f](#command-line-options) option. 

### Certificates

See [Certificate Management]({{'/gateway/certificate/' | relative_url}}) for managing these certificates. The __master_ca_cert__, __gateway_cert__, and __gateway_key__ are needed only when [master_gateway.use](#master_gateway) is true. 

```json
{
  "cert": {
    "dir": "cert",
    "ca_cert": "ca.crt",
    "ca_key": "ca_key.pem",
    "server_cert": "server.crt",
    "server_key": "server_key.pem",
    "master_ca_cert": "master_ca.crt",
    "gateway_cert": "gateway1.crt",
    "gateway_key": "gateway1_key.pem",
    "self_signed": true
  }
}
```
{: #cert}

| Name | Description |
| -----| ----------- |
| dir  | The folder in which the certificates reside. It can be either an absolute or a relative path |
| ca_cert | The root CA certificate in PEM format |
| ca_key | The private key of the root CA in PEM format | 
| server_cert | The server certificate in PEM format. __[+ V1.10.0]__ It has to meet [the server certificate rule]({{'/gateway/fips/' | relative_url}}#server-certificate) |
| server_key | The private key of the server certificate in PEM format |
| master_ca_cert | The root CA of the master gateway in PEM format |
| gateway_cert | The client certificate in PEM format to connect to the master gateway  |
| gateway_key | The private key of the client certificate in PEM format |

### Device server

The gateway consists of two servers, the device server and the gRPC server. The device server handles the connections with BioStar devices, while the gRPC server manages the RPC connections with client applications. 
> **⚠️ Important:** The UDP port is fixed internally. Therefore, if multiple gateways are run on a single physical server, port conflicts may occur. Ensure proper configuration to avoid such conflicts.
```json
{
  "device_server": {
    "ip": "",
    "port": 51212,
    "ssl_port": 51213,
    "reconnect_interval": 30000,
    "detect_network_interval": 10000
  }
}
```

| Name | Description |
| -----| ----------- |
| ip  | The address of the device server. If it is "", it means the same as INADDR_ANY |
| port | The port of the device server. The default is 51212 |
| ssl_port | The SSL port of the device server. The default is 51213 |
| reconnect_interval | If you use [the asynchronous API]({{'/api/connect/' | relative_url}}#asynchronous-connection), the gateway will try to reconnect to a disconnected device after this interval in milliseconds. |
| detect_network_interval | __[+ 1.7.1]__ The interval at which the gateway detects changes on the network (connected, disconnected, etc.). Set in millisec, reducing this time will result in faster detection, but may cause significant network load. The recommended setting is 10 seconds or longer. |


### RPC server

```json
{
  "rpc_server": {
    "ip": "0.0.0.0",
    "port": 4000,
    "max_recv_size": 75497472
  }
}
```

| Name | Description |
| -----| ----------- |
| ip  | __[+ V1.9.2]__ The network interface the gRPC server binds to. `""` or `"0.0.0.0"` listens on all interfaces (the default), so Client SDKs running on other hosts can connect. Set a specific NIC address (e.g. `"192.168.0.2"`) or `"127.0.0.1"` to restrict which interface accepts connections. In earlier versions this value was ignored and the server always listened on all interfaces. All gRPC traffic is protected by SSL and certificate verification regardless of this setting |
| port | The port of the gRPC server. The default is 4000. Since all communication with gRPC clients use SSL, there is no separate SSL port |
| max_recv_size | The largest size of gRPC packet in bytes. If you are to use [the UpgradeFirmware API]({{'/api/device/' | relative_url}}#upgradefirmware), it should be larger than the size of the firmware file | 


### Timeout

```json
{
  "timeout": {
    "cmd": 10000,
    "long_cmd": 20000,
    "upgrade_cmd": 30000,
    "input_cmd": 20000,
    "face_input_cmd": 60000,
    "keep_alive": 32000
  }
}
```

These timeout values are for the commands between the gateway and devices. All values are in milliseconds. 

| Name | Description |
| -----| ----------- |
| cmd | The timeout for generic commands |
| long_cmd | The timeout for getting large data such as user information and event logs |
| upgrade_cmd | The timeout for upgrading firmware |
| input_cmd | The timeout for the commands waiting for user inputs |
| face_input_cmd | The timeout for enrolling a face |
| keep_alive | The heartbeat timeout for device connections. The gateway will send keep alive packets with this interval. To prevent unnecessary packets, set this value larger than 30000ms - the heartbeat timeout from the devices |


### Master gateway

If you want the device gateway to connect to a master gateway, you have to configure the below options accordingly. You also have to specify the related certificates in the [cert](#certificates) section. 

```json
{
  "master_gateway": {
    "use": false,
    "ip": "192.168.11.1",
    "port": 4010
  }
}
```
{: #master_gateway}

| Name | Description |
| -----| ----------- |
| use | True if the device gateway should connect to a master gateway |
| ip | The address of the master gateway |
| port | The port of the master gateway |

### TLS

__[+ V1.10.0]__ The lowest TLS version the gateway accepts. It is one setting for every TLS session of the gateway: the SSL port of the device server, the gRPC port, and the connection to the master gateway.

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
* **Check the devices before setting `"1.3"`.** A device whose firmware has no TLS 1.3 no longer connects over SSL; see [With TLS 1.3 only]({{'/gateway/fips/' | relative_url}}#with-tls-13-only). Connections without SSL are not affected.
* A client application needs a gRPC runtime whose TLS library has TLS 1.3; see [Client SDKs]({{'/gateway/fips/' | relative_url}}#client-sdks).
* The master gateway has [the same setting]({{'/master/config/' | relative_url}}#tls) in its own configuration file. A device gateway and a master gateway connect with each other whatever the two values are.
* The setting is independent of [FIPS 140-3 mode]({{'/gateway/fips/' | relative_url}}): it works the same in both modes.

### Log

As default, the gateway writes only warning and error messages. You can set the debugging level and configure the log files.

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
{: #device_gateway_log}

| Name | Description |
| -----| ----------- |
| level | The logging level between 0 and 5. 5 is the most verbose level and 0 means no logging at all. The default level is 3 |
| use_file | If true, write the logging messages into the specified log files |
| filename | If __use_file__ is true, write the logging messages into the files starting with this filename |
| max_size_MB | The maximum size of a log file in MB. If the size of the log file exceeds this limit, a new file will be created |
| max_days | The maximum number of days to retain old log files based on the timestamp encoded in their filename. If it is 0, retain all the log files |
| max_backups | The maximum number of old log files to retain. If it is 0, retain all the log files |
| append_mode | __[+ 1.8.0]__ When __use_file__ is true, if append_mode is true, the file is opened in append mode or created if it does not exist. If this value is false, the file is always created. The default is false. |
