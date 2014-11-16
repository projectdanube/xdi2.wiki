Messaging targets are an important concept of the [[xdi2-messaging]] and [[xdi2-transport-http]] components. They are the primary mechanism for providing the data behind an XDI endpoint, and they are responsible for executing messages and producing message results.

A messaging target can be mounted by the [[endpoint registry]] of the [[xdi2-transport-http]] component and exposed as an XDI endpoint that can receive and process XDI messages.

Some messaging targets have an owner, which is expressed as a cloud number such as **[=]!:uuid:1111**.

The by far most important messaging target is the [[GraphMessagingTarget]], which can expose a native XDI graph from the [[xdi2-core]] component.

### Interfaces and Classes

* **[xdi2.messaging.target.MessagingTarget](http://projectdanube.github.io/xdi2/apidocs/xdi2/messaging/target/MessagingTarget.html)**: A MessagingTarget can process XDI messages and produce a result graph. 
* **[xdi2.messaging.target.AddressHandler](http://projectdanube.github.io/xdi2/apidocs/xdi2/messaging/target/AddressHandler.html)**: An AddressHandler can execute an XDI operation against an address.
* **[xdi2.messaging.target.StatementHandler](http://projectdanube.github.io/xdi2/apidocs/xdi2/messaging/target/StatementHandler.html)**: A StatementHandler can execute an XDI operation against a statement given in a cross-reference.
* **[xdi2.messaging.target.ExecutionContext](http://projectdanube.github.io/xdi2/apidocs/xdi2/messaging/context/ExecutionContext.html)**: MessagingTargets as well as Contributors and Interceptors can use the ExecutionContext to store and share state. 
