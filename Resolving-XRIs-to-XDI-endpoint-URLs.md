The [xdi2-xrinet](https://github.com/peacekeeper/xdi2-xrinet) project offers a combined XRI/XDI discovery proxy service, which can resolve XRIs to their XDI endpoint URLs, based on the data in the XRI Global Registry Service (GRS).

The [[xdi2-client]] component contains a resolver class which facilitates talking to this service.

### Interfaces and Classes

* **xdi2.resolution.XDIResolver**: XDI resolver that can talk to an XDI discovery proxy service.

### Example Use

	package xdi2.samples;
	
	import xdi2.client.http.XDIHttpClient;
	import xdi2.resolution.XDIResolutionResult;
	import xdi2.resolution.XDIResolver;
	
	public class XDIResolverSample {
	
		public static void main(String[] args) throws Exception {
	
			XDIResolver resolver = new XDIResolver();
			resolver.setXdiClient(new XDIHttpClient("http://xri2xdi.net/"));    // this is the default
	
			XDIResolutionResult result = resolver.resolve("=markus");
	
			System.out.println("I-Number: " + result.getInumber());    // =!91F2.8153.F600.AE24
			System.out.println("URI: " + result.getUri());             // https://xdi.fullxri.com/=!91F2.8153.F600.AE24/
		}
	}