This [[interceptor|interceptors]] simply returns a plain HTTP status and empty body.

### Interfaces and Classes

* **[xdi2.transport.impl.http.interceptor.impl.StatusHttpTransportInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/transport/impl/http/interceptor/impl/StatusHttpTransportInterceptor.html)**

### Properties

* (none)

### Example Spring Bean

	<bean class="xdi2.transport.impl.http.interceptor.impl.StatusHttpTransportInterceptor">
		<property name="path" value="/status" />
		<property name="status" value="200" />
	</bean>