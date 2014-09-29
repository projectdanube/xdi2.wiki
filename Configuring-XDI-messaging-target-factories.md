The [[xdi2-transport]] component uses its [[configuration files]] to configure XDI [[messaging target factories]], which can be used to dynamically create [[messaging targets]] at runtime.

### Spring Beans

The [Java Spring Framework](http://www.springsource.org/) and its Inversion of Control principles are used to configure the messaging target factories.

Every Spring bean in the **WEB-INF/applicationContext.xml** whose name starts with a slash ('/') and ends with a '/*' is expected to be a messaging target factory. The bean name becomes the relative path at which the messaging target factory is "mounted". The path also becomes the root for the messaging targets that are instantiated by the messaging target factory.

Many important classes of the XDI2 library are compatible with the Spring bean mechanism, for example implementations of the **GraphFactory** and **Graph** interfaces.
