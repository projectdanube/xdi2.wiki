This is an [interceptor](interceptors) that uses [[XDI routing]] to forward XDI messages received by a [messaging target](messaging targets).

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.RoutingInterceptor](http://projectdanube.github.io/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/RoutingInterceptor.html)**

### Properties

* **xdiAgent**: An **XDIAgent** for [[XDI routing]] of XDI messages to their target.
* **requireRoute**: Whether an excption should be thrown if no valid route is found.
* **skipSiblingInterceptors**: Whether to skip sibling interceptors.
* **skipMessagingTarget**: Whether to skip the messaging target.
