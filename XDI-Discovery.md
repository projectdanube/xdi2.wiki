The [xdi2-xrinet](https://github.com/peacekeeper/xdi2-xrinet) project offers a combined XRI/XDI discovery proxy service, which can resolve XRIs to their XDI endpoint URLs, based on the data in the XRI Global Registry Service (GRS).

The [[xdi2-client]] component contains a resolver class which facilitates talking to this service.

### Interfaces and Classes

* **[xdi2.discovery.XDIDiscoveryClient](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryClient.html)**
* **[xdi2.discovery.XDIDiscoveryResult](http://projectdanube.github.com/xdi2/apidocs/xdi2/discovery/XDIDiscoveryResult.html)**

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
