The [[xdi2-xri2xdi]] component contains an XDI discovery proxy service, which can resolve XRIs to their XDI endpoint URLs, based on the data in the XRI Global Registry Service (GRS). One instance of this XDI discovery proxy service is deployed at http://xri2xdi.net for public use.

The [[xdi2-client]] component contains a resolver class which facilitates talking to the XDI discovery proxy service.

### Interfaces and Classes

* **xdi2.resolution.XDIResolver**: XDI resolver that can talk to an XDI discovery proxy service.

### Example XDI message

	=somename$($msg)$(!1234)$do/$get/=markus

### Example XDI message result

	()/()/$xdi
	()/()/(())
	()/()/(=!91F2.8153.F600.AE24)
	()/()/=!91F2.8153.F600.AE24
	()/()/=markus
	$xdi/()/$*($v)
	$xdi$*($v)/()/$!1
	(=!91F2.8153.F600.AE24)/()/$!($uri)
	()/$is$is/(())
	(())/$is/()
	(=!91F2.8153.F600.AE24)$!($uri)/$is+/$xdi$*($v)$!1
	=markus/$is/=!91F2.8153.F600.AE24
	(=!91F2.8153.F600.AE24)$!($uri)/!/(data:,https:%2F%2Fxdi.fullxri.com%2F=!91F2.8153.F600.AE24%2F)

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