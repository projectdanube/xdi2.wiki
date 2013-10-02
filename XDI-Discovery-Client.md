The [[xdi2-client]] component contains client functionality for XDI discovery. Given an identifier such as a Cloud Name, or discovery key, useful information such a Cloud Number, a public key, or additional services, can be discovered.

The first (required) step is to send an XDI discovery request to a registry service.

The second (optional) step is to send an XDI discovery request to the XDI authority associated with the identifier.

### Interfaces and Classes

* **[xdi2.discovery.XDIDiscoveryClient](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryClient.html)**
* **[xdi2.discovery.XDIDiscoveryResult](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryResult.html)**

### Related Components

The [[xdi2-webtools]] component as well as the [xdi2-tools](https://github.com/projectdanube/xdi2-tools) project contain human-friendly frontends for the XDI discovery client.

The [xdi2-xrinet](https://github.com/projectdanube/xdi2-xrinet) project implements a registry service backed by the XRI Global Registry Service (GRS) and the XRI Resolution 2.0 protocol.

### Caching

Currently, no caching is implemented.

### Example Use

	package xdi2.example.client;
	
	import xdi2.client.http.XDIHttpClient;
	import xdi2.core.xri3.XDI3Segment;
	import xdi2.discovery.XDIDiscoveryClient;
	import xdi2.discovery.XDIDiscoveryResult;
	
	public class XDIDiscoverySample {
	
		public static void main(String[] args) throws Exception {
	
			XDIDiscoveryClient discovery = new XDIDiscoveryClient();
			discovery.setRegistryXdiClient(new XDIHttpClient("http://mycloud.neustar.biz:12220/"));
	
			XDIDiscoveryResult resultFromRegistry = discovery.discoverFromRegistry(XDI3Segment.create("=markus"));
	
			System.out.println("Cloud Number: " + resultFromRegistry.getCloudNumber());
			System.out.println("URI: " + resultFromRegistry.getXdiEndpointUri());
	
			if (resultFromRegistry.getXdiEndpointUri() != null && resultFromRegistry.getCloudNumber() != null) {
	
				XDIDiscoveryResult resultFromAuthority = discovery.discoverFromAuthority(resultFromRegistry.getXdiEndpointUri(), resultFromRegistry.getCloudNumber());
	
				System.out.println("Cloud Number: " + resultFromAuthority.getCloudNumber());
				System.out.println("URI: " + resultFromAuthority.getXdiEndpointUri());
			}
		}
	}