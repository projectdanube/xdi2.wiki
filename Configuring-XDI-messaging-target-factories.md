The [[xdi2-server]] component uses its [[configuration files]] to configure XDI [[messaging target factories]], which can be used to dynamically configure [[messaging targets]] at runtime.

### Spring Beans

The [Java Spring Framework](http://www.springsource.org/) and its Inversion of Control principles are used to configure the messaging target factories.

Every Spring bean in the **WEB-INF/applicationContext.xml** whose name starts with a slash ('/') and ends with a '/*' is expected to be a messaging target factory. The bean name becomes the relative path at which the messaging target factory is "mounted". The path also becomes the root for the messaging targets that are instantiated by the messaging target factory.

Many important classes of the XDI² library are compatible with the Spring bean mechanism, for example implementations of the **GraphFactory** and **Graph** interfaces.

### The RegistryGraphMessagingTargetFactory

This is a useful messaging target factory that uses an XDI graph as a basis to decide what messaging targets to instantiate. Basically, every remote root node in that "registry graph" becomes a messaging target. Like any other graph, it can be stored in any of the [supported backend stores](Available backend storage for XDI graphs), and it can be augmented by [[contributors]] and [[interceptors]].

The following configuration sets up the RegistryGraphMessagingTargetFactory at the relative path **/users/***:

	<!-- MESSAGING TARGET FACTORY at /users/* -->

	<bean id="registrygraphfactory" class="xdi2.core.impl.file.FileGraphFactory">
		<property name="path" value="registry.xdi" />
		<property name="mimeType" value="text/xdi;contexts=0;ordered=1" />
	</bean>

	<bean id="registrygraph" factory-bean="registrygraphfactory" factory-method="openGraph" />

	<bean name="/users/*" class="xdi2.server.factory.impl.RegistryGraphMessagingTargetFactory">
		<property name="graphFactory">
			<bean class="xdi2.core.impl.memory.MemoryGraphFactory" />
		</property>
		<property name="registryGraph" ref="registrygraph" />
	</bean>

Note that since this messaging target factory uses a special "registry graph", that graph can of course also be exposed as a messaging target and therefore modified through XDI messaging.

The following configuration sets up an XDI endpoint for the registry graph at the relative path **/registry**:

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
				<bean class="xdi2.messaging.target.interceptor.impl.LinkContractsInterceptor">
					<property name="linkContractsGraph" ref="registrygraph" />
				</bean>
			</util:list>
		</property>
	</bean>

### Adding a new messaging target to the registry

With the above configuration in place, an XDI client could send an XDI message like the following to add a remote root to the registry graph, which effectively instantiates a new messaging target:

	@!9999$($msg)$(!1)/$is()/(@!9999)
	@!9999$($msg)$(!1)/$do/$do
	@!9999$($msg)$(!1)$secret$!($token)/!/(data:,s3cret)
	@!9999$($msg)$(!1)$do/$add/(()/()/(=!3333))
	@!9999$($msg)$(!1)$do/$add/((=newuser)/$is/(=!3333))
	@!9999$($msg)$(!1)$do/$add/(=!3333$secret$!($token)/!/(data:,newsecret))

The new messaging target then becomes available at the relative path **/users/=!3333** and is initialized with a [[BootstrapInterceptor]].

### Removing a messaging target from the registry

An XDI client can also send an XDI message to remove a remote root from the registry graph, which effectively removes the corresponding messaging target:

	@!9999$($msg)$(!1)/$is()/(@!9999)
	@!9999$($msg)$(!1)/$do/$do
	@!9999$($msg)$(!1)$secret$!($token)/!/(data:,s3cret)
	@!9999$($msg)$(!1)$do/$del/(=!3333)
	@!9999$($msg)$(!1)$do/$del/(=newuser)
	@!9999$($msg)$(!1)$do/$del/=!3333$secret$!($token)

After this, the messaging target at the relative path **/users/=!3333** no longer exists, and the server would return an HTTP 404 error.
