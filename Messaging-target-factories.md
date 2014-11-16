Messaging target factories are an important concept of the [[xdi2-transport-http]] component. They make it possible to dynamically create [[messaging targets]] at runtime.

A messaging target factory can be mounted by the [[endpoint registry]] of the [[xdi2-transport-http]] component.

The by far most important messaging target factory is the [[RegistryGraphMessagingTargetFactory]], which can dynamically create messaging targets based on the contents of a "registry graph". Another messaging target factory is the [[AnyGraphMessagingTargetFactory]].

### Interfaces and Classes

* **[xdi2.server.factory.MessagingTargetFactory](http://peacekeeper.github.com/xdi2/apidocs/xdi2/server/factory/MessagingTargetFactory.html)**: A MessagingTargetFactory can dynamically create MessagingTargets at runtime.
