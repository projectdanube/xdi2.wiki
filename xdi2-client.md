An XDI client that can send messages to an XDI endpoint [.jar] 

### Topics

* [[Applying XDI messages to a local XDI graph]]
* [[Sending XDI messages to an XDI endpoint]]
* [[Resolving XRIs to XDI endpoint URLs]]

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-client</artifactId>
		<version>0.1-SNAPSHOT</version>
		<scope>compile</scope>
	</dependency>

### Quick Example

This assumes that an XDI server is running at localhost:8080

	package xdi2.samples;
	
	import org.apache.log4j.Level;
	import org.apache.log4j.LogManager;
	
	import xdi2.client.XDIClient;
	import xdi2.client.http.XDIHttpClient;
	import xdi2.core.io.XDIWriter;
	import xdi2.core.io.XDIWriterRegistry;
	import xdi2.core.xri3.impl.XRI3Segment;
	import xdi2.messaging.Message;
	import xdi2.messaging.MessageEnvelope;
	import xdi2.messaging.MessageResult;
	
	public class SimpleClientSample {
	
	    static XDIWriter writer = XDIWriterRegistry.forFormat("XDI/JSON", null);
	
	    static XDIClient client = new XDIHttpClient("http://localhost:8080/xdi/mem-graph");
	
	    static void doAdd() throws Exception {
	
	        MessageEnvelope messageEnvelope = new MessageEnvelope();
	        Message message = messageEnvelope.getMessage(new XRI3Segment("=sender"), true);
	        message.createAddOperation(new XRI3Segment("(=markus+name/!/(data:,Markus))"));
	
	        client.send(messageEnvelope, null);
	    }
	
	    static void doGet() throws Exception {
	
	        MessageEnvelope messageEnvelope = new MessageEnvelope();
	        Message message = messageEnvelope.getMessage(new XRI3Segment("=sender"), true);
	        message.createGetOperation(new XRI3Segment("()"));
	
	        MessageResult messageResult = new MessageResult();
	        client.send(messageEnvelope, messageResult);
	        writer.write(messageResult.getGraph(), System.out);
	    }
	
	    static void doDel() throws Exception {
	
	        MessageEnvelope messageEnvelope = new MessageEnvelope();
	        Message message = messageEnvelope.getMessage(new XRI3Segment("=sender"), true);
	        message.createDelOperation(new XRI3Segment("()"));
	
	        client.send(messageEnvelope, null);
	    }
	
	    public static void main(String[] args) throws Exception {
	
	        LogManager.getLogger("xdi2").setLevel(Level.OFF);
	
	        // run a $add message
	
	        System.out.println("Running $add");
	        doAdd();
	
	        // run a $get message
	
	        System.out.println("Running $get");
	        doGet();
	
	        // run a $del message
	
	        System.out.println("Running $del");
	        doDel();
	
	        // run a $get message
	
	        System.out.println("Running $get");
	        doGet();
	    }
	}