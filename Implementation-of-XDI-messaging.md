### Interfaces and Classes

* **xdi2.messaging.MessageEnvelope**: An XDI message envelope, represented as a graph.
* **xdi2.messaging.MessageCollection**: An XDI message collection, represented as a context node.
* **xdi2.messaging.Message**: An XDI message, represented as a context node.
* **xdi2.messaging.Operation**: An XDI messaging operation, represented as a relation.
* **xdi2.messaging.MessageResult**: An XDI message result, represented as a graph.
* **xdi2.messaging.target.MessagingTarget**: A MessagingTarget can process XDI messages and produce a result graph.

### Diagram

This diagram shows how the [[xdi2-server]] executes an XDI message envelope against a [[messaging target|messaging targets]] to produce an XDI message result.

![XDI2 HTTP POST processing](http://peacekeeper.github.com/xdi2/images/XDI2-MESSAGINGTARGET.png)