This [[interceptor|interceptors]] enforces link contracts while a message is executed.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.LinkContractInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/linkcontract/LinkContractInterceptor.html)**

### Properties

* **linkContractsGraph**: A graph that contains the link contracts to be enforced.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.linkcontract.LinkContractInterceptor">
		<property name="linkContractsGraph" ref="graph1" />
	</bean>
