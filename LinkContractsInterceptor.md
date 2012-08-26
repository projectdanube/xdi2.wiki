This [[interceptor|interceptors]] enforces link contracts while a message is executed.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.LinkContractsInterceptor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/LinkContractsInterceptor.html)**

### Properties

* **linkContractsGraph**: A graph that contains the link contracts to be enforced.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.LinkContractsInterceptor">
		<property name="linkContractsGraph" ref="graph1" />
	</bean>
