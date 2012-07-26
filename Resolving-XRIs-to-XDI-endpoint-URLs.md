The [[xdi2-xri2xdi]] component contains an XDI discovery proxy service, which can resolve XRIs to their XDI endpoint URLs, based on the data in the XRI Global Registry Service (GRS). One instance of this service is deployed at http://xri2xdi.net for public use.

### Interfaces and Classes

* **xdi2.resolution.XDIResolver**: XDI resolver that can talk to an XDI discovery proxy service.

### Example use

    XdiResolver resolver = new XdiResolver();
    resolver.setXdiProxy("http://xri2xdi.net/");    // this is the default

    XdiResolutionResult result = resolver.resolve("=markus");

    System.out.println("I-Number: " + result.getInumber());    // =!91F2.8153.F600.AE24
    System.out.println("URI: " + result.getUri());             // https://xdi.fullxri.com/=!91F2.8153.F600.AE24/
