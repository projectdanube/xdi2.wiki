The [[xdi2-server]] component uses its [[configuration files]] to configure XDI [[messaging target factories]], which can be used to dynamically instantiate [[messaging targets]].

### Spring Beans

The [Java Spring Framework](http://www.springsource.org/) and its Inversion of Control principles are used to configure the messaging target factories.

Every Spring bean in the **WEB-INF/applicationContext.xml** whose name starts with a slash ('/') and ends with a '/*' is expected to be a messaging target factory. The bean name becomes the relative path at which the messaging target factory is "mounted". The path also becomes the root for the messaging targets that are instantiated by the messaging target factory.

Many important classes of the XDI² library are compatible with the Spring bean mechanism, for example implementations of the **GraphFactory** and **Graph** interfaces.

### The RegistryGraphMessagingTargetFactory

This is a useful messaging target factory that uses an XDI graph as a basis to decide what messaging targets to instantiate. Basically, every remote root node in that "registry graph" becomes a messaging target. Like any other graph, it can be stored in any of the [supported backend stores](Available backend storage for XDI graphs).

The following configuration sets up the RegistryGraphMessagingTargetFactory at the relative path **/users/***.

	<!-- MESSAGING TARGET FACTORY at /users/* -->

	<bean id="registrygraphfactory" class="xdi2.core.impl.file.FileGraphFactory">
		<property name="path" value="registry.xdi" />
	</bean>

	<bean id="registrygraph" factory-bean="registrygraphfactory" factory-method="openGraph" />

	<bean name="/users/*" class="xdi2.server.factory.impl.RegistryGraphMessagingTargetFactory">
		<property name="graphFactory">
			<bean class="xdi2.core.impl.memory.MemoryGraphFactory" />
		</property>
		<property name="registryGraph" ref="registrygraph" />
	</bean>

Note that since this messaging target factory uses a graph, that graph can of course also be exposed as a messaging target and therefore modified through XDI messaging. See for example the following configuration:

The following configuration sets up an XDI endpoint for the registry graph at the relative path **/registry**.

	<!-- MESSAGING TARGET at /registry -->
	<!-- MessagingTarget: GraphMessagingTarget backed by a FileGraph -->
	<!-- Interceptors: (none) -->

	<bean name="/registry" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
		<property name="graph" ref="registrygraph" />
		<property name="interceptors">
			<util:list>
				<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
					<property name="bootstrapOwner" value="@!9999" />
					<property name="bootstrapOwnerSynonyms">
						<util:list>
							<value>@myorg</value>
						</util:list>
					</property>
					<property name="bootstrapSharedSecret" value="s3cret" />
					<property name="bootstrapLinkContract" value="true" />
				</bean>
				<bean class="xdi2.messaging.target.interceptor.impl.VariablesInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.CheckOwnerInterceptor" />
			</util:list>
		</property>
	</bean>