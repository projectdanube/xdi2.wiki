Given an implementation of the **Graph** interface, the [[xdi2-core]] component provides classes to (de-)serialize that graph, i.e. to read/write it from/to a string. This is done using one of the supported serialization formats, such as **XDI/JSON** or **XDI DISPLAY**. Note that these serialization formats are loss-less, i.e. no matter which format is used, the XDI graph remains the same.

### Interfaces and Classes

* **[xdi2.core.io.XDIReader](http://peacekeeper.github.com/xdi2/apidocs/xdi2/core/io/XDIReader.html)**: XDI reader interface for de-serializing a graph
* **[xdi2.core.io.XDIWriter](http://peacekeeper.github.com/xdi2/apidocs/xdi2/core/io/XDIWriter.html)**: XDI writer interface for serializing a graph
* **[xdi2.core.io.XDIReaderRegistry](http://peacekeeper.github.com/xdi2/apidocs/xdi2/core/io/XDIReaderRegistry.html)**: XDI reader registry for getting a suitable XDIReader
* **[xdi2.core.io.XDIWriterRegistry](http://peacekeeper.github.com/xdi2/apidocs/xdi2/core/io/XDIWriterRegistry.html)**: XDI writer registry for getting a suitable XDIWriter

### Example

To de-serialize a graph (i.e. read a graph from a string, file, stream, etc.), an instance of the **XDIReader** interface is needed. An **XDIReader** can be obtained in a number of ways using the **XDIReaderRegistry**:

	Graph graph = MemoryGraphFactory.getInstance().openGraph();
	XDIReader reader = XDIReaderRegistry.forFormat("XDI/JSON", null);
	reader.read(graph, new FileReader(new File("myxdigraph.json")));

There is also an implementation of **XDIReader** that attempts to detect the serialization format automatically:

	XDIReader autoReader = XDIReaderRegistry.getAuto();

To serialize a graph (i.e. write a graph to a string, file, stream, etc.), an instance of the **XDIWriter** interface is needed. An **XDIWriter** can be obtained in a number of ways using the **XDIWriterRegistry**:

	Graph graph = ...;
	XDIWriter writer = XDIWriterRegistry.forFormat("XDI DISPLAY", null);
	writer.write(graph, System.out);

There are also a number of "shortcuts" throughout the XDI2 library that use **XDIReader** and **XDIWriter** functionality.

For example, the **toString()** methods on the **Graph** interface:

	Graph graph = ...;
	System.out.println(graph.toString());	// prints the graph in the default serialization format
	System.out.println(graph.toString("XDI DISPLAY", null)); prints the graph in the XDI DISPLAY serialization format

Or the **parseGraph()** methods on the **GraphFactory** interface:

	String graphString = ...;
	GraphFactory graphFactory = MemoryGraphFactory.getInstance();
	Graph graph = graphFactory.parseGraph(graphString, "XDI/JSON", null);	// opens a graph and fills it with serialized data from a string

### See also

* [XdiGraphModel](https://wiki.oasis-open.org/xdi/XdiGraphModel) on the OASIS XDI TC wiki
