This [[interceptor|interceptors]] throws an exception when $add, $mod or $del operations are attempted on given contexts of the target graph.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.ReadOnlyInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/ReadOnlyInterceptor.html)**

### Properties

* **readOnlyAddresses**: A list of XDI addresses of read-only context nodes in the graph.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.ReadOnlyInterceptor">
		<property name="readOnlyAddresses">
			<util:list>
				<value>=!1111+email</value>
				<value>=!1111+name</value>
			</util:list>
		</property>
	</bean>
