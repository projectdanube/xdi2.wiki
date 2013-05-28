This is a useful [messaging target factory](messaging target factories) that uses an XDI graph from the [[xdi2-core]] component as a basis to decide what [messaging targets](messaging targets) to create on the XDI server. Every peer root node in this "registry graph" becomes a messaging target. Like any other graph, the "registry graph" can be stored in any of the [supported backend stores](Available backend storage for XDI graphs), and it can itself be mounted as a messaging target, which effectively makes it possible to provision and remove messaging targets at runtime.

### Interfaces and Classes

* **[xdi2.server.factory.impl.RegistryGraphMessagingTargetFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/server/factory/impl/RegistryGraphMessagingTargetFactory.html)**

### Properties

* **graphFactory**: The XDI graph factory to use for creating new instances of the [[GraphMessagingTarget]].
* **registryGraph**: The XDI graph to use to determine what messaging targets to create.

### Example Configuration

The following configuration sets up the ***RegistryGraphMessagingTargetFactory*** at the relative path **/users/***:

	<!-- MESSAGING TARGET FACTORY at /users/* -->

	<bean id="registryGraphFactory" class="xdi2.core.impl.wrapped.file.FileGraphFactory">
		<property name="path" value="registry.xdi" />
		<property name="mimeType" value="text/xdi;ordered=1" />
	</bean>

	<bean id="registryGraph" factory-bean="registryGraphFactory" factory-method="openGraph" />

	<bean name="/users/*" class="xdi2.server.factory.impl.RegistryGraphMessagingTargetFactory">
		<property name="prototypeMessagingTarget" ref="prototypeMessagingTarget" />
		<property name="registryGraph" ref="registryGraph" />
	</bean>

It references a "prototype messaging target" which is used as a template for instantiating new messaging targets:

	<!-- MESSAGING TARGET TO BE USED AS A PROTOTYPE FOR MESSAGING TARGET FACTORIES -->

	<bean id="prototypeGraphFactory" class="xdi2.core.impl.memory.MemoryGraphFactory">
	</bean>

	<bean id="prototypeGraph" factory-bean="prototypeGraphFactory" factory-method="openGraph" />

	<bean id="prototypeMessagingTarget" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
		<property name="graph" ref="prototypeGraph" />
		<property name="interceptors">
			<util:list>
				<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
					<property name="bootstrapLinkContract" value="true" />
					<property name="bootstrapPublicLinkContract" value="true" />
				</bean>
				<bean class="xdi2.messaging.target.interceptor.impl.VariablesInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.RefInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.ToInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
					<property name="secretTokenAuthenticator">
						<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.GraphSecretTokenAuthenticator">
							<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
							<property name="secretTokenGraph" ref="registryGraph" />
						</bean>
					</property>
				</bean>
				<bean class="xdi2.messaging.target.interceptor.impl.linkcontract.LinkContractInterceptor" />
			</util:list>
		</property>
	</bean>

Note that since this messaging target factory uses a special "registry graph", that graph can of course also be exposed as a messaging target and therefore modified through XDI messaging. Also not that, for the purpose of authentication, the "registry graph" also serves as the "secret token graph" of the [[AuthenticationSecretTokenInterceptor]].

The following configuration sets up an XDI endpoint for the registry graph at the relative path **/registry**:

	<!-- REGISTRY MESSAGING TARGET -->

	<bean name="/registry" class="xdi2.messaging.target.impl.graph.GraphMessagingTarget">
		<property name="graph" ref="registrygraph" />
		<property name="interceptors">
			<util:list>
				<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
					<property name="bootstrapOwner" value="[=]!BDF3.1FB.E70C.3958" />
					<property name="bootstrapOwnerSynonyms">
						<util:list>
							<value>=danube</value>
						</util:list>
					</property>
					<property name="bootstrapLinkContract" value="true" />
					<property name="bootstrapPublicLinkContract" value="true" />
				</bean>
				<bean class="xdi2.messaging.target.interceptor.impl.VariablesInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.RefInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.ToInterceptor" />
				<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
					<property name="secretTokenAuthenticator">
						<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.StaticSecretTokenAuthenticator">
							<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
							<property name="localSaltAndDigestSecretTokens">
								<util:map>
									<entry key="[=]!BDF3.1FB.E70C.3958" value="xdi2-digest:00000000-0000-0000-0000-000000000000:a7292f2347aef29a9e4c05d35764019106143a339b6e9bb39faee53103e1d6f55e49213d77d16a326a91bab0fc6885779d04e2e4470125720860cf54f872b3bb" />
								</util:map>
							</property>
						</bean>
					</property>
				</bean>
				<bean class="xdi2.messaging.target.interceptor.impl.LinkContractInterceptor" />
			</util:list>
		</property>
	</bean>

### Adding a new messaging target to the registry

With the above configuration in place, an XDI client could send an XDI message like the following to add a remote root to the registry graph, which effectively instantiates a new messaging target:

	[=]!BDF3.1FB.E70C.3958[$msg]!1/$is()/([=]!BDF3.1FB.E70C.3958)
	[=]!BDF3.1FB.E70C.3958[$msg]!1/$do/$do
	[=]!BDF3.1FB.E70C.3958[$msg]!1$secret<$token>&/&/"s3cr3t"
	[=]!BDF3.1FB.E70C.3958[$msg]!1$do/$add/((=danube=newuser)/$is/([=]!BDF3.1FB.E70C.3958!3333))
	[=]!BDF3.1FB.E70C.3958[$msg]!1$do/$add/(([=]!BDF3.1FB.E70C.3958!3333)$digest$secret<$token>&/&/"xdi2-digest:00000000-0000-0000-0000-000000000000:84c4be8d00f0bfc6bfd9f4e8e323338ec59f694ff5c8ef60096fe0b4c16b74d29b4965b7fba9a86d99d3afef73416fb19a7952869a6a3ae3c3d3b4070b6195eb")

### Testing the new messaging target

The new messaging target then becomes available at the relative path **/users/[=]!BDF3.1FB.E70C.3958!3333** and is initialized with a [[BootstrapInterceptor]]. It could be tested with a message like the following:

	[=]!BDF3.1FB.E70C.3958!3333[$msg]!1/$is()/([=]!BDF3.1FB.E70C.3958!3333)
	[=]!BDF3.1FB.E70C.3958!3333[$msg]!1/$do/$do
	[=]!BDF3.1FB.E70C.3958!3333[$msg]!1$secret<$token>&/&/"newuser"
	[=]!BDF3.1FB.E70C.3958!3333[$msg]!1$do/$get/()

### Removing a messaging target from the registry

An XDI client can also send an XDI message to remove a remote root from the registry graph, which effectively removes the corresponding messaging target:

	[=]!BDF3.1FB.E70C.3958[$msg]!1/$is()/([=]!BDF3.1FB.E70C.3958)
	[=]!BDF3.1FB.E70C.3958[$msg]!1/$do/$do
	[=]!BDF3.1FB.E70C.3958[$msg]!1$secret<$token>&/&/"s3cr3t"
	[=]!BDF3.1FB.E70C.3958[$msg]!1$do/$del/([=]!BDF3.1FB.E70C.3958!3333)
	[=]!BDF3.1FB.E70C.3958[$msg]!1$do/$del/(=danube=newuser)
	[=]!BDF3.1FB.E70C.3958[$msg]!1$do/$del/[=]!BDF3.1FB.E70C.3958!3333

After this, the messaging target at the relative path **/users/[=]!BDF3.1FB.E70C.3958!3333** no longer exists, and the server would return an HTTP 404 error.