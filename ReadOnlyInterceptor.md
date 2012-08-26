This [[interceptor|interceptors]] can initialize an empty XDI graph with basic bootstrapping data, such as the owner XRI of the graph, a shared secret, and an initial "root link contract".

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.ReadOnlyInterceptor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/ReadOnlyInterceptor.html)**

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
