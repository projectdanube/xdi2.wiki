The [[xdi2-client]] component's main purpose is to send XDI message envelopes to XDI endpoints, in order to retrieve or modify data in an XDI graph.

Multiple **messages** can be sent in a single **message envelope**. Messages contain **operation** such as **$get**, **$set**, or **$del**.

Messages contain references to **link contracts**, which authorize the operations. Messages optionally contain authentication materials, such as a **secret token** or **cryptographic signature**.

### Interfaces and Classes

* **[xdi2.client.XDIClient](http://projectdanube.github.com/xdi2/apidocs/xdi2/client/XDIClient.html)**
* **[xdi2.client.http.XDIHttpClient](http://projectdanube.github.com/xdi2/apidocs/xdi2/client/http/XDIHttpClient.html)**

### Example

For an example, see:

* [[https://github.com/projectdanube/xdi2-example-client/blob/master/src/main/java/xdi2/example/client/SimpleClient.java]]
