The [[xdi2-server]] uses the following configuration files:

## applicationContext.xml

This is the main configuration file of the XDI2 server.

Its purpose is to "mount" [[messaging targets]] and [[messaging target factories]] at the specified URLs, where they are exposed as XDI endpoints that can receive and process incoming XDI messages.

Its basic structure is as follows:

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

		<!-- CONFIGURE MESSAGING TARGETS AND MESSAGING TARGET FACTORIES HERE -->

	</beans>

For more information, see:
* [[Configuring XDI messaging targets]]
* [[Configuring XDI messaging target factories]]

## WEB-INF/web.xml

This configuration file is used if the server is started as a web application (see [[Startup and shutdown]]). It should look as follows:

	<?xml version="1.0" encoding="UTF-8"?>
	<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
		xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
		id="WebApp_ID" version="2.5">
	
		<display-name>xdi2-server</display-name>
	
		<!-- XDI FILTER -->
	
		<filter>
			<filter-name>EndpointFilter</filter-name>
			<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
			<init-param>
				<param-name>targetFilterLifecycle</param-name>
				<param-value>true</param-value>
			</init-param>
		</filter>
	
		<filter-mapping>
			<filter-name>EndpointFilter</filter-name>
			<servlet-name>EndpointServlet</servlet-name>
		</filter-mapping>
	
		<!-- XDI SERVLET -->
	
		<servlet>
			<servlet-name>EndpointServlet</servlet-name>
			<servlet-class>org.springframework.web.context.support.HttpRequestHandlerServlet</servlet-class>
		</servlet>
	
		<servlet-mapping>
			<servlet-name>EndpointServlet</servlet-name>
			<url-pattern>/xdi/*</url-pattern>
			<url-pattern>/xdi/</url-pattern>
		</servlet-mapping>
	
		<!-- SPRING -->
	
		<listener>
			<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
		</listener>
	
	</web-app>

The "root path" of the server may be modified by adjusting the **&lt;url-pattern /&gt;** as necessary.

Other than that, no change to this file should be necessary under normal circumstances.

## jetty-applicationContext.xml

This configuration file is used if the server is started from the command line or in embedded mode (see [[Startup and shutdown]]). It should look as follows:
