Implementation of the XDI graph model and several higher-level features [.jar]

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-core</artifactId>
		<version>${xdi2-version}</version>
		<scope>compile</scope>
	</dependency>

### Quickstart

	Graph graph = MemoryGraphFactory.getInstance().openGraph();
	graph.setStatement(XDIStatement.create("=markus<#email>&/&/\"markus@projectdanube.org\""));
	graph.setStatement(XDIStatement.create("=markus/#friend/=animesh"));
	
	System.out.println(graph.toString("XDI/JSON", null));

### Tutorials

* [[Implementation of the XDI graph model]]
* [[How to (de-)serialize XDI graphs]]
* [[Available backend storage for XDI graphs]]
* [[How to work with dictionaries]]
* [[How to work with literal data types]]
* [[How to work with link contracts and policies]]

### Components

* [[XDI2 plugins]]
* [[XDI2 parsers]]

### Examples

For examples, see the following Github repository:

* [[https://github.com/projectdanube/xdi2-example-core]]
