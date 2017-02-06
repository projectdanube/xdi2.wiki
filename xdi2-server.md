The XDI server that provides the HTTP and WebSocket transport. See [[xdi2-transport-http]] and [[xdi2-transport-websocket]].

A public deployment of the XDI2 server is available at https://server.xdi2.org/xdi/.

### Topics

* [[Messaging containers]]
* [[Messaging container factories]]
* [[Startup and shutdown]]
* [[Configuration files]]
* [[Configuring XDI messaging containers]]
* [[Configuring XDI messaging container factories]]
* [[HTTP POST processing]]

### Components

* [[Messaging container factories]]
  * [[AnyGraphMessagingContainerFactory]]
  * [[RegistryGraphMessagingContainerFactory]]
* [[Interceptors]]
  * [[DebugHttpTransportInterceptor]]
  * [[StatusHttpTransportInterceptor]]
  * [[RedirectHttpTransportInterceptor]]

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-server</artifactId>
		<version>${xdi2-version}</version>
		<scope>compile</scope>
	</dependency>

### Quickstart

    cd server-war
    mvn jetty:run

Then go to:

    http://localhost:8080/

### Examples

For examples, see the following Github repository:

* [[https://github.com/projectdanube/xdi2-example-server]]
