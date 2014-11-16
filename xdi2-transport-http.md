An HTTP transport (server) that exposes XDI endpoints at HTTP(S) URIs

### Topics

* [[The XDI server]]
* [[Messaging target factories]]
  * [[AnyGraphMessagingTargetFactory]]
  * [[RegistryGraphMessagingTargetFactory]]
* [[Startup and shutdown]]
* [[Configuration files]]
* [[Configuring XDI messaging targets]]
* [[Configuring XDI messaging target factories]]
* [[Messaging target registry]]
* [[Interceptors]]
  * [[DebugHttpTransportInterceptor]]
  * [[StatusHttpTransportInterceptor]]
  * [[RedirectHttpTransportInterceptor]]
  * [[XriResolutionHttpTransportInterceptor]]
* [[HTTP POST processing]]

### Quickstart

    cd server
    mvn jetty:run

Then (with default configuration) XDI endpoints are available at:

    http://localhost:8080/xdi/mem-graph/
    http://localhost:8080/xdi/bdb-graph/
    http://localhost:8080/xdi/file-graph/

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
