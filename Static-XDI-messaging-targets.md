The [[xdi2-server]] component uses the ***WEB-INF/applicationContext.xml*** file to configure static XDI messaging targets.

### Example 1

The following configuration sets up a simple XDI endpoint backed by an in-memory store at path /xdi/mem-graph

	<?xml version="1.0" encoding="UTF-8" ?>
	<beans xmlns="http://www.springframework.org/schema/beans" xmlns:util="http://www.springframework.org/schema/util" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.0.xsd http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-2.0.xsd">

	<!-- XDI Servlet -->

	<bean id="EndpointServlet" class="xdi2.server.EndpointServlet" />

	<!-- Messaging Targets -->

	<bean id="graphfactory1" class="xdi2.core.impl.memory.MemoryGraphFactory" />

	<bean id="graph1" factory-bean="graphfactory1" factory-method="openGraph" />

	<bean name="/mem-graph" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
		<property name="graph" ref="graph1" />
	</bean>

	</beans>
