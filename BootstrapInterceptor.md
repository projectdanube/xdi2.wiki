This [[interceptor|interceptors]] can initialize an empty XDI graph with basic bootstrapping data, such as the owner XDI address of the graph, and initial link contracts.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.BootstrapInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/BootstrapInterceptor.html)**

### Properties

* **bootstrapOwner**: The address of the graph's XDI authority.
* **bootstrapOwnerSynonyms**: A list of synonym addresses of the graph's XDI authority.
* **bootstrapRootLinkContract**: Whether to store a "root" link contract in the graph that gives full access to the owner XDI authority.
* **bootstrapPublicLinkContract**: Whether to store a "public" link contract in the graph that gives public $get access to a public context in the graph.
* **bootstrapGraph**: Additional initial graph contents, i.e. all XDI statements from this property will be added to new graph.
* **bootstrapMessageEnvelope**: An initial message envelope that will be executed against the new graph.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
		<property name="bootstrapOwner" value="[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24" />
		<property name="bootstrapOwnerSynonyms">
			<util:list>
				<value>=markus</value>
			</util:list>
		</property>
		<property name="bootstrapRootLinkContract" value="true" />
		<property name="bootstrapPublicLinkContract" value="true" />
	</bean>

### Example Bootstrapping Data

With the above information, the new graph will be initialized as follows:

	()/$is$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	$do/$all/()
	$public$do/$get/$public
	$do$if$and/$true/({$from}/$is/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	(=markus)/$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)/$ref/()
	=markus/$ref/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24
	$do$if$and/$true/({$msg}$secret<$token><$valid>&/&/true)
