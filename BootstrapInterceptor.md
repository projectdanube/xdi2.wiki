This [[interceptor|interceptors]] can initialize an empty XDI graph with basic bootstrapping data, such as the owner XRI of the graph, a shared secret, and an initial "root link contract".

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.BootstrapInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/BootstrapInterceptor.html)**

### Properties

* **bootstrapOwner**: The owner XRI of the graph (typically an I-Number).
* **bootstrapOwnerSynonyms**: A list of synonyms of the owner XRI (typically one or more I-Names).
* **bootstrapLinkContract**: Whether to store a "root" link contract in the graph that gives full access to the owner XRI.
* **bootstrapPublicLinkContract**: Whether to store a "public" link contract in the graph that gives public $get access to a public context in the graph.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
		<property name="bootstrapOwner" value="=!91F2.8153.F600.AE24" />
		<property name="bootstrapOwnerSynonyms">
			<util:list>
				<value>=markus</value>
			</util:list>
		</property>
		<property name="bootstrapLinkContract" value="true" />
		<property name="bootstrapPublicLinkContract" value="true" />
	</bean>

### Example Bootstrapping Data

With the above information, the following data will be added to an empty graph:

	()/()/$do
	()/()/$secret
	()/()/(=!91F2.8153.F600.AE24)
	()/()/=!91F2.8153.F600.AE24
	()/()/=markus
	$do/()/$if
	$do$if/()/$($and)
	$do$if$($and)/()/$!(!508f50e8-966a-4668-81b5-e83ad4847fef)
	$secret/()/$!($token)
	()/$is$is/(=!91F2.8153.F600.AE24)
	$do/$all/()
	$do/$is$do/=!91F2.8153.F600.AE24
	(=!91F2.8153.F600.AE24)/$is/()
	=markus/$is/=!91F2.8153.F600.AE24
	$do$if$($and)$!(!508f50e8-966a-4668-81b5-e83ad4847fef)/!/(data:,xdi.getGraphValue%28'$secret$!%28$token%29'%29%20!=%20null%20&&%20%28xdi.getGraphValue%28'$secret$!%28$token%29'%29%20==%20xdi.getMessageProperty%28'$secret$!%28$token%29'%29%29)
	$secret$!($token)/!/(data:,s3cret)
