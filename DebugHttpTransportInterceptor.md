This [[interceptor|interceptors]] can display a status page of the XDI2 server. For example, if you are running the server on localhost, the URL of the status page would be **http://localhost:8080/xdi**. The page displays [[messaging targets]], [[messaging target factories]], [[interceptors]] and [[contributors]] that are active on the server.

### Interfaces and Classes

* **[xdi2.transport.impl.http.interceptor.impl.DebugHttpTransportInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/transport/impl/http/interceptor/impl/DebugHttpTransportInterceptor.html)**

### Properties

* (none)

### Example Spring Bean

	<bean class="xdi2.transport.impl.http.interceptor.impl.DebugEndpointServletInterceptor" />