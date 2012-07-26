### Example use of XdiResolver

The [[xdi2-client]] component has a class called XdiResolver to facilitate talking to an instance of this XDI discovery proxy service.

### Example use

    XdiResolver resolver = new XdiResolver();
    resolver.setXdiProxy("http://xri2xdi.net/");    // this is the default

    XdiResolutionResult result = resolver.resolve("=markus");

    System.out.println("I-Number: " + result.getInumber());    // =!91F2.8153.F600.AE24
    System.out.println("URI: " + result.getUri());             // https://xdi.fullxri.com/=!91F2.8153.F600.AE24/
