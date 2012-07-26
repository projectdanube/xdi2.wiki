The [[xdi2-server]] uses the following configuration files:

### WEB-INF/web.xml

The **WEB-INF/web.xml** file should look like this 



(the root path **/xdi/** may be modified):

The file should look like this:

	<?xml version="1.0" encoding="UTF-8"?>
	<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xmlns="http://java.sun.com/xml/ns/javaee" xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
		xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"
		id="WebApp_ID" version="2.5">
	
		<display-name>xdi2-server</display-name>
	
		<!-- XDI SERVER -->
	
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

### WEB-INF/applicationContext.xml

The main configuration file of the XDI server is **WEB-INF/applicationContext.xml**.

Its purpose is to "mount" [[Messaging targets]] at specified URLs, where they are exposed as XDI endpoints that can receive and process incoming XDI messages.

For more information, see:
* [[Static XDI messaging targets]]
* [[Dynamic XDI messaging targets]]
