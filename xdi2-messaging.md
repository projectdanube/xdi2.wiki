Implementation of XDI messaging, including message envelopes, messages, and operations.

### Example Use

	import java.io.FileReader;
	
	import xdi2.core.Graph;
	import xdi2.core.impl.memory.MemoryGraphFactory;
	import xdi2.core.io.XDIReader;
	import xdi2.core.io.XDIReaderRegistry;
	import xdi2.core.io.XDIWriter;
	import xdi2.core.io.XDIWriterRegistry;
	import xdi2.core.xri3.impl.XRI3Segment;
	import xdi2.messaging.Message;
	import xdi2.messaging.MessageContainer;
	import xdi2.messaging.MessageEnvelope;
	import xdi2.messaging.MessageResult;
	import xdi2.messaging.target.impl.graph.GraphMessagingTarget;
	
	public class Test {
	
		public static void main(String[] args) throws Exception {
	
			XDIReader reader = XDIReaderRegistry.forFormat("XDI/JSON");
			XDIWriter writer = XDIWriterRegistry.forFormat("XDI/JSON");
	
			// load an XDI graph and create a messaging target
			
			Graph graph = MemoryGraphFactory.getInstance().openGraph();
			reader.read(graph, new FileReader("test.json"), null);
			GraphMessagingTarget graphMessagingTarget = new GraphMessagingTarget();
			graphMessagingTarget.setGraph(graph);
			
			// create a message
			
			MessageEnvelope messageEnvelope = MessageEnvelope.newInstance();
			MessageContainer messageContainer = messageEnvelope.getMessageContainer(new XRI3Segment("=sender"), true);
			Message message = messageContainer.createMessage();
			message.createGetOperation(messageEnvelope.getGraph().getRootContextNode().getXri());
	
			// execute the message
			
			MessageResult messageResult = MessageResult.newInstance();
			graphMessagingTarget.execute(messageEnvelope, messageResult, null);
			
			// serialize the result
			
			writer.write(messageResult.getGraph(), System.out, null);
		}
	}
