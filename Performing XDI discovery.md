The [[xdi2-client]] component contains client functionality for XDI discovery. Given an identifier such as a cloud name, or discovery key, useful information such a cloud number, a public key, or additional services, can be discovered.

The first (required) step is to send an XDI discovery request to a discovery service.

The second (optional) step is to send an XDI discovery request to the XDI authority associated with the identifier.

### Interfaces and Classes

* **[xdi2.discovery.XDIDiscoveryClient](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryClient.html)**
* **[xdi2.discovery.XDIDiscoveryResult](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryResult.html)**

### Related Components

The [[xdi2-webtools]] component as well as the [xdi2-tools](https://github.com/projectdanube/xdi2-tools) project contain human-friendly frontends for the XDI discovery client.

### Caching

[Ehcache](http://ehcache.org) is used to cache discovery results. A custom cache can be set using properties on the ***XDIDiscoveryClient*** instance.

### Example

For an example, see:

* [[https://github.com/projectdanube/xdi2-example-client/blob/master/src/main/java/xdi2/example/client/XDIDiscoverySample.java]]
