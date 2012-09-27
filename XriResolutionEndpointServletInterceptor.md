This [[interceptor|interceptors]] uses an XDI graph to enable the XDI2 server to also act as an XRI Resolution 2.0 server. Basically, every remote root node in that "registry graph" becomes a resolvable XRI. Like any other graph, the "registry graph" can be stored in any of the [supported backend stores](Available backend storage for XDI graphs), and it can itself be mounted as a [messaging target](messaging targets).

### Interfaces and Classes

* **[xdi2.server.interceptor.impl.XriResolutionEndpointServletInterceptor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/server/interceptor/impl/XriResolutionEndpointServletInterceptor.html)**

### Properties

* **resolvePath**: The relative path at which the XDI2 server will respond to XRI Resolution 2.0 requests.
* **targetPath**: The relative path of XDI endpoints for the resolvable XRIs.
* **registryGraph**: The XDI graph to use to determine what XRIs can be resolved.

### Example Spring Bean

	<bean class="xdi2.server.interceptor.impl.XriResolutionEndpointServletInterceptor">
		<property name="resolvePath" value="/resolve" />
		<property name="targetPath" value="/users" />
		<property name="registryGraph" ref="registrygraph" />
	</bean>

### Resolution Service Endpoint (SEP) for the Parent Authority

In order for XRI Resolution 2.0 to work with the XDI2 server, a parent XRI must include an Authority Resolution Service Endpoint that correctly points to the XDI2 server. For example, assuming an I-Name **=danube** with I-Number **=!BDF3.1FB.E70C.3958**, and assuming an XDI2 server running at **http://xdi2.projectdanube.org/xdi/**:

	<?xml version="1.0" encoding="UTF-8"?>
	<XRD version="2.0" xmlns="xri://$xrd*($v*2.0)">
		<Query>*danube</Query>
		<Status ceid="off" cid="verified" code="100" />
		<ServerStatus code="100" />
		<Expires>2012-09-27T11:40:30.000Z</Expires>
		<ProviderID>xri://=</ProviderID>
		<LocalID>!bdf3.1fb.e70c.3958</LocalID>
		<CanonicalID>=!BDF3.1FB.E70C.3958</CanonicalID>
		<Service priority="10">
			<ProviderID>xri://=!BDF3.1FB.E70C.3958</ProviderID>
			<Type select="true">xri://$res*auth*($v*2.0)</Type>
			<MediaType select="true">application/xrds+xml</MediaType>
			<URI append="qxri" priority="1">http://xdi2.projectdanube.org/xdi/resolve/
			</URI>
		</Service>
	</XRD>

Further assuming that the "registry graph" contains the remote root node **(=!BDF3.1FB.E70C.3958!3333)**, the XRI **=!BDF3.1FB.E70C.3958!3333** should be resolvable according to XRI Resolution 2.0, for example by using the following XRI resolution services:
* http://xri.net/=!BDF3.1FB.E70C.3958!3333?_xrd_r=application/xrds+xml;debug=1;sep=false
* http://xri2xdi.net/=!BDF3.1FB.E70C.3958!3333

### See also

* [XRI Resolution 2.0](http://docs.oasis-open.org/xri/2.0/specs/xri-resolution-V2.0.html) on the OASIS XRI TC wiki