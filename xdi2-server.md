An XDI server exposing XDI endpoints that can receive and process incoming XDI messages [.war] 

### Topics

* [[The XDI server]]
* [[Configuration files]]
* [[Configuring static XDI messaging targets]]
* [[Configuring dynamic XDI messaging targets]]
* [[The endpoint servlet]]
* [[The endpoint registry]]

### Diagrams

* [[Diagram: xdi2-server Startup/Shutdown]]
* [[Diagram: xdi2-server HTTP POST]]
* [[Diagram: xdi2-server Messaging Target Execution]]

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
