This [[interceptor|interceptors]] throws an exception when $set or $del operations are attempted on given contexts of the target graph.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.ReadOnlyInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/ReadOnlyInterceptor.html)**

### Properties

* **readOnlyAddresses**: A list of XDI addresses of read-only context nodes in the graph.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.ReadOnlyInterceptor">
		<property name="readOnlyAddresses">
			<util:list>
				<value>[=]:uuid:!1111&lt;#email&gt;</value>
				<value>[=]:uuid:!1111&lt;#name&gt;</value>
			</util:list>
		</property>
	</bean>
