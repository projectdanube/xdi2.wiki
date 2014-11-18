An HTTP transport (server) that exposes XDI endpoints at HTTP(S) URIs

### Topics

* [[Startup and shutdown]]
* [[Configuration files]]
* [[Messaging target registry]]
* [[Configuring XDI messaging targets]]
* [[Configuring XDI messaging target factories]]
* [[Messaging target factories]]
  * [[AnyGraphMessagingTargetFactory]]
  * [[RegistryGraphMessagingTargetFactory]]
* [[Interceptors]]
  * [[DebugHttpTransportInterceptor]]
  * [[StatusHttpTransportInterceptor]]
  * [[RedirectHttpTransportInterceptor]]
  * [[XriResolutionHttpTransportInterceptor]]
* [[HTTP POST processing]]

### Quickstart

    cd transport-http-war
    mvn jetty:run

Then go to:

    http://localhost:8080/

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-transport-http</artifactId>
		<version>${xdi2-version}</version>
		<scope>compile</scope>
	</dependency>

### Examples

For examples, see the following Github repository:

* [[https://github.com/projectdanube/xdi2-example-server]]
