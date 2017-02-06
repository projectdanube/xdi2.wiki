Messaging container factories are an important concept of the [[xdi2-transport-http]] component. They make it possible to dynamically create [[messaging containers]] at runtime.

A messaging container factory can be mounted by the [[endpoint registry]] of the [[xdi2-transport-http]] component.

The by far most important messaging container factory is the [[RegistryGraphMessagingContainerFactory]], which can dynamically create messaging containers based on the contents of a "registry graph". Another messaging container factory is the [[AnyGraphMessagingContainerFactory]].

### Interfaces and Classes

* **[xdi2.transport.impl.http.factory.MessagingContainerFactory](http://projectdanube.github.io/xdi2/apidocs/xdi2/transport/impl/http/factory/MessagingContainerFactory.html)**: A MessagingContainerFactory can dynamically create MessagingContainers at runtime.
