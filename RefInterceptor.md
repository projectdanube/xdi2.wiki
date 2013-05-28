This [[interceptor|interceptors]] checks for **$ref** and **$rep** equivalence links in the target of an XDI operation, and follows them accordingly.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.RefInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/RefInterceptor.html)**

### Properties

* (none)

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.RefInterceptor" />
