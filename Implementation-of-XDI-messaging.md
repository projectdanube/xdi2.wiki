### Interfaces and Classes

* **[xdi2.messaging.MessageEnvelope](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/MessageEnvelope.html)**: An XDI message envelope, represented as a graph.
* **[xdi2.messaging.MessageCollection](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/MessageCollection.html)**: An XDI message collection, represented as a context node.
* **[xdi2.messaging.Message](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/Message.html)**: An XDI message, represented as a context node.
* **[xdi2.messaging.Operation](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/Operation.html)**: An XDI messaging operation, represented as a relation.
* **[xdi2.messaging.MessageResult](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/MessageResult.html)**: An XDI message result, represented as a graph.
* **[xdi2.messaging.container.MessagingContainer](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/container/MessagingContainer.html)**: A MessagingContainer can process XDI messages and produce a result graph.
* **[xdi2.messaging.container.AddressHandler](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/container/AddressHandler.html)**: An AddressHandler can handle an XDI operation on an XDI address.
* **[xdi2.messaging.container.StatementHandler](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/container/StatementHandler.html)**: An StatementHandler can handle an XDI operation on an XDI statement.

### Diagram

This diagram shows how the [[xdi2-transport]] component executes an XDI message envelope against a [[messaging container|messaging containers]] to produce an XDI message result.

Several hook methods such as **before()** and **after()** are provided that can be overridden by subclasses.

The primary mechanism within a messaging container to execute XDI operations is via the **AddressHandler** and **StatementHandler** interfaces, which are called depending on whether a given XDI operation applies to an XDI address or XDI statement.

[[Contributors]] can also handle XDI operations and typically add special functionality to certain parts of an XDI graph.

[[Interceptors]] can be attached at all important points to influence the overall execution process.

![XDI2-MESSAGINGTARGET.png](https://raw.github.com/peacekeeper/xdi2/master/resources/XDI2-MESSAGINGTARGET.png)

Source: [XDI2.vsd](https://raw.github.com/peacekeeper/xdi2/master/resources/XDI2.vsd)
