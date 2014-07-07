This [[interceptor|interceptors]] can initialize an empty XDI graph with basic bootstrapping data, such as the graph owner's XDI authority, or initial link contracts.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.BootstrapInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/BootstrapInterceptor.html)**

### Properties

* **bootstrapOwner**: The graph owner's XDI authority.
* **bootstrapOwnerSynonyms**: A list of synonyms of the graph owner's XDI authority.
* **bootstrapRootLinkContract**: Whether to create a "root" link contract in the graph that gives full access to the owner XDI authority.
* **bootstrapPublicLinkContract**: Whether to create a "public" link contract in the graph that gives public $get access to a public context in the graph.
* **bootstrapTimestamp**: Whether to store a timestamp when the graph is created.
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
		<property name="bootstrapGraph">
			<value>
				{$self}$to$anon$from$public$do/$get/{$self}$msg$encrypt$keypair&lt;$public&gt;&lt;$key&gt;
				{$self}$to$anon$from$public$do/$get/({$self}$msg$encrypt$keypair/$is+/{})
				{$self}$to$anon$from$public$do/$get/{$self}$msg$sig$keypair&lt;$public&gt;&lt;$key&gt;
				{$self}$to$anon$from$public$do/$get/({$self}$msg$sig$keypair/$is+/{})
			</value>
		</property>
		<property name="bootstrapMessageEnvelope">
			<value>
				$anon[$msg]!1$do/$do$keypair/({$self}$msg$encrypt$keypair/$is+/$rsa$2048)
				$anon[$msg]!1$do/$do$keypair/({$self}$msg$sig$keypair/$is+/$rsa$2048)
			</value>
		</property>
	</bean>

### Example Bootstrapping Data

With the above configuration, the new graph will be initialized as follows:

	/$is$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)/$ref/
	(=markus)/$is$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	=markus/$ref/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24/$is$ref/=markus
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$from$do$if$and/$true/({$from}/$is/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$from$do/$all/
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$from$do$if$and$or/$true/({$msg}<$secret><$token><$valid>&/&/true)
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$from$do$if$and$or/$true/({$msg}<$sig><$valid>&/&/true)
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/(/$is$ref/{})
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24/$is$ref/{})
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/(=markus/$ref/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$public
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$encrypt$keypair<$public><$key>
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$encrypt$keypair/$is+/{})
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$sig$keypair<$public><$key>
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$to$anon$from$public$do/$get/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$sig$keypair/$is+/{})
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$encrypt$keypair<$private><$key>&/&/"MIIEvAIB..."
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$encrypt$keypair<$public><$key>&/&/"MIIBIjAN..."
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$encrypt$keypair/$is+/$rsa$2048
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$sig$keypair<$private><$key>&/&/"MIIEvQIB..."
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$sig$keypair<$public><$key>&/&/"MIIB..."
	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24$msg$sig$keypair/$is+/$rsa$2048
