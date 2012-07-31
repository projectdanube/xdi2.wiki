This [[interceptor|interceptors]] can initialize an empty XDI graph with basic bootstrapping data, such as the owner XRI of the graph, a shared secret, and an initial "root" link contract".

### Properties

* **bootstrapOwner**: The owner XRI of the graph (typically an I-Number).
* **bootstrapOwnerSynonyms**: A list of synonyms of the owner XRI (typically one or more I-Names).
* **bootstrapSharedSecret**: A shared secret to store in the graph.
* **bootstrapLinkContract**: Whether to store a "root" link contract in the graph that gives full access to the owner XRI.

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.BootstrapInterceptor">
		<property name="bootstrapOwner" value="=!91F2.8153.F600.AE24" />
		<property name="bootstrapOwnerSynonyms">
			<util:list>
				<value>=markus</value>
			</util:list>
		</property>
		<property name="bootstrapSharedSecret" value="s3cret" />
		<property name="bootstrapLinkContract" value="true" />
	</bean>

### Example Bootstrapping Data

With the above information, the following data will be added to an empty graph:

	{
	"(=!91F2.8153.F600.AE24)/$is" : [ "()" ],
	"$do$!($if)$*($and)$!2db39321-f1af-4228-903c-3628b89de1cb/!" : [ "xdi.getGraphValue('$secret$!($token)') == xdi.getMessageProperty('$secret$!($token)')" ],
	"$do/$all" : [ "()" ],
	"$do/$is$do" : [ "=!91F2.8153.F600.AE24" ],
	"$secret$!($token)/!" : [ "s3cret" ],
	"=markus/$is" : [ "=!91F2.8153.F600.AE24" ],
	"()/$is$is" : [ "(=!91F2.8153.F600.AE24)" ]
	}
