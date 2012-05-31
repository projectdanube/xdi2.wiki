Basic implementation of the graph model.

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
* **xdi2.core.util**: Various XDI relation tools

### How to include with Maven


	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-core</artifactId>
		<version>0.1-SNAPSHOT</version>
		<scope>compile</scope>
	</dependency>


### Example Use


	import xdi2.core.ContextNode;
	import xdi2.core.Graph;
	import xdi2.core.impl.memory.MemoryGraphFactory;
	import xdi2.core.io.XDIWriterRegistry;
	import xdi2.core.xri3.impl.XRI3SubSegment;
	
	public class Test {
	
		public static void main(String[] args) throws Exception {
	
			Graph graph = MemoryGraphFactory.getInstance().openGraph();
	
			ContextNode root = graph.getRootContextNode();
			ContextNode markus = root.createContextNode(new XRI3SubSegment("=markus"));
			ContextNode name = markus.createContextNode(new XRI3SubSegment("+name"));
			ContextNode email = markus.createContextNode(new XRI3SubSegment("+email"));
			name.createLiteral("Markus Sabadello");
			email.createLiteral("markus.sabadello@gmail.com");
	
			System.out.println("Serialization in XDI/JSON: \n");
			XDIWriterRegistry.forFormat("XDI/JSON").write(graph, System.out, null);
			System.out.println();
	
			System.out.println("Serialization in XDI statements:\n");
			XDIWriterRegistry.forFormat("STATEMENTS").write(graph, System.out, null);
		}
	}


### Output


	Serialization in XDI/JSON: 
	
	{
	"()/()": [
	   "=markus"
	],
	"=markus/()": [
	   "+email",
	   "+name"
	],
	"=markus+email/!" : [ "markus.sabadello@gmail.com" ],
	"=markus+name/!" : [ "Markus Sabadello" ]
	}

	Serialization in XDI statements:

	=markus+email/!/(data:,markus.sabadello@gmail.com)
	=markus+name/!/(data:;base64,TWFya3VzIFNhYmFkZWxsbw==)
