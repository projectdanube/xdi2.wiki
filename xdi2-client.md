An XDI client that can send messages to an XDI endpoint, including discovery [.jar] 

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-client</artifactId>
		<version>${xdi2-version}</version>
		<scope>compile</scope>
	</dependency>

### Quickstart

	XDIAgent xdi = new XDIBasicAgent();
	
	ContextNode context = xdi.get(XDIAddress.create("=markus<#email>&"), null);
	System.out.println(context.getLiteral().getLiteralDataString());

### Tutorials

* [[Sending XDI messages to an XDI endpoint]]
* [[Performing XDI discovery]]
* [[Discovering cloud names]]
* [[Authenticating to an XDI endpoint]]
* [[Retrieving a private key from an XDI endpoint]]
* [[Applying XDI messages to a local XDI graph]]

### Components

* [[XDI clients]]
* [[XDI agents]]

### Examples

For examples, see the following Github repository:

* [[https://github.com/projectdanube/xdi2-example-client]]
