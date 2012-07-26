Implementation of the XDI graph model and basic features [.jar]

* [[Overview of xdi2-core]]
* [[How to start working with an XDI graph]]
* [[Available backend storage for XDI graphs]]
* [[How to (de-)serialize XDI graphs]]
* [[How to work with multiplicity]]
* [[How to work with dictionaries]]

### Structure

Interfaces related to the graph model:

* **xdi2.core.Graph**: XDI graph interface
* **xdi2.core.ContextNode**: XDI context node interface
* **xdi2.core.Relation**: XDI relation interface
* **xdi2.core.Literal**: XDI literal interface

Store implementations:

* **xdi2.core.impl.memory**: In-memory store
* **xdi2.core.impl.keyvalue.map**: Store based on Java's Map and Set interfaces
* **xdi2.core.impl.keyvalue.properties**: Store based on .properties files
* **xdi2.core.impl.keyvalue.bdb**: Berkeley DB based store

Other functionality:

* **xdi2.core.xri3**: XRI 3.0 syntax parser
* **xdi2.core.io**: (De-)serialization of XDI graphs
* **xdi2.core.util**: Various XDI related tools

### How to include with Maven


	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-core</artifactId>
		<version>0.1-SNAPSHOT</version>
		<scope>compile</scope>
	</dependency>


### Example Use

	package xdi2.samples;
	
	import xdi2.core.ContextNode;
	import xdi2.core.Graph;
	import xdi2.core.impl.memory.MemoryGraphFactory;
	import xdi2.core.io.XDIWriterRegistry;
	import xdi2.core.xri3.impl.XRI3SubSegment;
	
	public class SimpleCoreSample {
	
	    public static void main(String[] args) throws Exception {
	
	        Graph graph = MemoryGraphFactory.getInstance().openGraph();
	
	        ContextNode root = graph.getRootContextNode();
	        ContextNode markus = root.createContextNode(new XRI3SubSegment("=markus"));
	        ContextNode name = markus.createContextNode(new XRI3SubSegment("+name"));
	        ContextNode email = markus.createContextNode(new XRI3SubSegment("+email"));
	        name.createLiteral("Markus Sabadello");
	        email.createLiteral("markus.sabadello@gmail.com");
	
	        System.out.println("Serialization in XDI/JSON: \n");
	        XDIWriterRegistry.forFormat("XDI/JSON", null).write(graph, System.out);
	        System.out.println();
	
	        System.out.println("Serialization in XDI statements:\n");
	        XDIWriterRegistry.forFormat("XDI DISPLAY", null).write(graph, System.out);
	    }
	}