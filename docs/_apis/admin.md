---
title: "Administration API"
toc_label: "Administration"  
---

## Information

### GetInfo

Get the information of a gateway: its version and its [FIPS 140-3 mode]({{'/gateway/fips/' | relative_url}}). The device gateway and the master gateway both provide this API, and each returns its own information.

```protobuf
message GetInfoResponse {
  string version;
  string buildDate;
  bool fipsMode;
  string fipsModuleVersion;
}
```
{: #GetInfoResponse }

| Response |

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| version | string | Name and version of the gateway, for example __G-SDK Device Gateway V1.10.0__ |
| buildDate | string | Build date of the gateway |
| fipsMode | bool | [+ 1.10.0] True if the TLS sessions of the gateway run in FIPS 140-3 mode |
| fipsModuleVersion | string | [+ 1.10.0] Version of the validated cryptographic module built into the gateway, for example __v1.26.0__. Empty if the gateway has none |

[+ 1.10.0] The two FIPS fields are read as follows.

| fipsMode | fipsModuleVersion | Meaning |
| -------- | ----------------- | ------- |
| true | v1.26.0 | The default. The TLS sessions of the gateway use the module. |
| false | v1.26.0 | The gateway was started in the normal mode. |
| false | (empty) | The gateway has no FIPS 140-3 mode: device_gateway_386.exe, or a gateway of V1.9 or earlier. |

The mode is fixed when the gateway starts, so there is no API that changes it. Refer to [FIPS 140-3 Mode]({{'/gateway/fips/' | relative_url}}) for how to start a gateway in the normal mode.

A client connected to a master gateway gets the information of the master gateway: the call is not passed on to a device gateway, and the request has no field that names one. The FIPS 140-3 mode of the device gateways of the tenant is read from the master gateway with [Gateway.Get]({{'/api/gateway/' | relative_url}}#get) (__fipsMode__ and __fipsModuleVersion__ of each [GatewayInfo]({{'/api/gateway/' | relative_url}}#GatewayInfo)). A device gateway also keeps serving its own gRPC port while it is connected to a master gateway, so __GetInfo__ can be called on a connection to that device gateway itself, with its address, the port of __rpc_server__ in its configuration file (4000 by default) and its root CA certificate. See [Checking the mode]({{'/gateway/fips/' | relative_url}}#checking-the-mode).
{: .notice--info}

