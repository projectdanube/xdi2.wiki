The [[xdi2-server]] component uses its [[configuration files]] to configure XDI [[messaging targets]].

## Spring Beans

The [Java Spring Framework](http://www.springsource.org/) and its Inversion of Control principles are used to configure the messaging targets.

Every Spring bean in the **applicationContext.xml** configuration file whose name starts with a slash ('/') is expected to be a messaging target. The bean name becomes the relative path at which the messaging target is "mounted" and exposed as an XDI endpoint that can receive and process incoming XDI messages.

Many important classes of the XDI² library are compatible with the Spring bean mechanism, for example implementations of the **GraphFactory** and **Graph** interfaces.

## A Simple XDI Endpoint

The simplest way to set up an XDI endpoint is as follows:

1. Instantiate an implementation of the **GraphFactory** interface as a Spring bean.
1. Use the **openGraph()** method of the **GraphFactory** bean to instantiate an implementation of the **Graph** interface.
1. Instantiate the **GraphMessagingTarget** class and set its "graph" property to the **Graph** bean.

The following configuration sets up a simple XDI endpoint backed by an in-memory graph at the relative path **/mem-graph**.

	<?xml version="1.0" encoding="UTF-8" ?>
	<beans xmlns="http://www.springframework.org/schema/beans" xmlns:util="http://www.springframework.org/schema/util" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.0.xsd http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-2.0.xsd">
	
		<!-- XDI FILTER -->
	
		<bean id="EndpointFilter" class="xdi2.server.EndpointFilter">
			<property name="endpointServlet" ref="EndpointServlet" />
		</bean>
	
		<!-- XDI SERVLET -->
	
		<bean id="EndpointServlet" class="xdi2.server.EndpointServlet" init-method="init" destroy-method="destroy" />

		<!-- MESSAGING TARGET at /mem-graph -->

		<bean id="graphfactory" class="xdi2.core.impl.memory.MemoryGraphFactory" />

		<bean id="graph" factory-bean="graphfactory" factory-method="openGraph" />

		<bean name="/mem-graph" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
			<property name="graph" ref="graph" />
		</bean>

	</beans>

## A More Complex XDI Endpoint

[[Messaging targets]] can be assigned a list of [[interceptors]] that add specific functionality.

	<?xml version="1.0" encoding="UTF-8" ?>
	<beans xmlns="http://www.springframework.org/schema/beans" xmlns:util="http://www.springframework.org/schema/util" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.0.xsd http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-2.0.xsd">
	
		<!-- XDI FILTER -->
	
		<bean id="EndpointFilter" class="xdi2.server.EndpointFilter">
			<property name="endpointServlet" ref="EndpointServlet" />
		</bean>
	
		<!-- XDI SERVLET -->
	
		<bean id="EndpointServlet" class="xdi2.server.EndpointServlet" init-method="init" destroy-method="destroy">
			<property name="interceptors">
				<util:list>
					<bean class="xdi2.server.interceptor.impl.DebugEndpointServletInterceptor" />
				</util:list>
			</property>
		</bean>

		<!-- MESSAGING TARGET at /=markus -->
	
		<bean id="graphfactory" class="xdi2.core.impl.memory.MemoryGraphFactory">
		</bean>
	
		<bean id="graph" factory-bean="graphfactory" factory-method="openGraph" />
	
		<bean name="/=markus" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
			<property name="graph" ref="graph" />
			<property name="interceptors">
				<util:list>
					<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
						<property name="bootstrapOwner" value="=!91F2.8153.F600.AE24" />
						<property name="bootstrapOwnerSynonyms">
							<util:list>
								<value>=markus</value>
							</util:list>
						</property>
						<property name="bootstrapSharedSecret" value="s3cret" />
						<property name="bootstrapLinkContract" value="true" />
					</bean>
					<bean class="xdi2.messaging.target.interceptor.impl.VariablesInterceptor" />
					<bean class="xdi2.messaging.target.interceptor.impl.CheckOwnerInterceptor" />
					<bean class="xdi2.messaging.target.interceptor.impl.LinkContractsInterceptor">
						<property name="linkContractsGraph" ref="graph" />
					</bean>
				</util:list>
			</property>
		</bean>

	</beans>
