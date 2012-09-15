This [[interceptor|interceptors]] enables the XDI2 server to also act as an XRI Resolution server

### Interfaces and Classes

* **[xdi2.server.interceptor.impl.XriResolutionEndpointServletInterceptor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/server/interceptor/impl/XriResolutionEndpointServletInterceptor.html)**

### Properties

* **resolvePath**: The relative path at which the XDI2 server will respond to XRI Resolution requests.10
* **targetPath**: The relative path of XDI endpoints for the resolvable XRIs.
* **registryGraph**: The XDI graph to use to determine what XRIs can be resolved.

### Example Spring Bean

	<bean class="xdi2.server.interceptor.impl.XriResolutionEndpointServletInterceptor">
		<property name="resolvePath" value="/resolve" />
		<property name="targetPath" value="/users" />
		<property name="registryGraph" ref="registrygraph" />
	</bean>

### See also

* [XRI Resolution 2.0](http://docs.oasis-open.org/xri/2.0/specs/xri-resolution-V2.0.html) on the OASIS XRI TC wiki