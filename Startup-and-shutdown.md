#### Ways of starting the XDI2 server

The XDI2 server is at its core simply a Java web application that can be started in a number of different ways.

### mvn:jetty

TODO

### Deployed .war file

TODO

### Command line

### Embedded

TODO

## Startup and shutdown process

This diagram shows the steps when the [[xdi2-server]] is started and shut down.

[[Messaging targets]] and [[messaging target factories]] are initialized and mounted at their configured paths. Certain [[interceptors]] are also called to perform various other initialization work.

![XDI2-STARTUP-SHUTDOWN.png](https://raw.github.com/peacekeeper/xdi2/master/resources/XDI2-STARTUP-SHUTDOWN.png)

Source: [XDI2.vsd](https://raw.github.com/peacekeeper/xdi2/master/resources/XDI2.vsd)
