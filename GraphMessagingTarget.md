This [messaging target](messaging targets) can expose a native XDI graph from the [[xdi2-core]] component.

### Interfaces and Classes

* **[xdi2.messaging.target.impl.GraphMessagingTarget](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/impl/graph/GraphMessagingTarget.html)**

### Properties

* **graph**: The XDI graph to expose.

### Example Spring Bean

	<bean name="/mem-graph" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
		<property name="graph" ref="graph1" />
	</bean>
