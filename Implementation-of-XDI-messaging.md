### Interfaces and Classes

* **xdi2.messaging.MessageEnvelope**: An XDI message envelope, represented as a graph.
* **xdi2.messaging.MessageCollection**: An XDI message collection, represented as a context node.
* **xdi2.messaging.Message**: An XDI message, represented as a context node.
* **xdi2.messaging.Operation**: An XDI messaging operation, represented as a relation.
* **xdi2.messaging.MessageResult**: An XDI message result, represented as a graph.
* **xdi2.messaging.target.MessagingTarget**: A MessagingTarget can process XDI messages and produce a result graph.
* **xdi2.messaging.target.AddressHandler**: An AddressHandler can handle an XDI operation on an XDI address.
* **xdi2.messaging.target.StatementHandler**: An StatementHandler can handle an XDI operation on an XDI statement.

### Diagram

This diagram shows how the [[xdi2-server]] executes an XDI message envelope against a [[messaging target|messaging targets]] to produce an XDI message result.

Several hook methods such as before() and after() are provided that can be overridden by subclasses.

The primary mechanism within a messaging target to execute XDI operations is via the AddressHandler and StatementHandler interfaces, which are called depending on whether a given XDI operation applies to an XDI address or XDI statement.

[[Contributors]] can also handle XDI operations and typically add special functionality to certain parts of an XDI graph.

[[Interceptors]] can be attached at all important points to influence the overall execution process.

![XDI2 HTTP POST processing](http://peacekeeper.github.com/xdi2/images/XDI2-MESSAGINGTARGET.png)