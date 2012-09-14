An XDI server exposing XDI endpoints that can receive and process incoming XDI messages.

### Topics

* [[The XDI server]]
* [[Messaging target factories]]
  * [[AnyGraphMessagingTargetFactory]]
  * [[RegistryGraphMessagingTargetFactory]]
* [[Startup and shutdown]]
* [[Configuration files]]
* [[Configuring XDI messaging targets]]
* [[Configuring XDI messaging target factories]]
* [[Endpoint servlet]]
* [[Endpoint registry]]
* [[Interceptors]]
  * [[DebugEndpointServletInterceptor]]
  * [[RedirectEndpointServletInterceptor]]
  * [[XriResolutionEndpointServletInterceptor]]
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
		<artifactId>xdi2-server-logic</artifactId>
		<version>0.1-SNAPSHOT</version>
		<scope>compile</scope>
	</dependency>
