Messaging target factories are an important concept of the [[xdi2-server]] component. They make it possible to dynamically create [[messaging targets]] to process incoming XDI messages.

A messaging target factory can be mounted by the [[endpoint registry]] of the [[xdi2-server]] component.

The by far most important messaging target is the [[RegistryGraphMessagingTargetFactory]], which can dynamically create messaging targets based on the contents of a "registry graph".

### Interfaces and Classes

* **[xdi2.messaging.target.MessagingTargetFactory](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/MessagingTargetFactory.html)**: A MessagingTargetFactory can dynamically create MessagingTargets to process incoming XDI messages.
