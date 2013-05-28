This [[interceptor|interceptors]] looks for a secret token on an incoming XDI message, and invokes an instance of SecretTokenAuthenticator to authenticate the message.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/AuthenticationSecretTokenInterceptor.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.SecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/SecretTokenAuthenticator.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.StaticSecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/StaticSecretTokenAuthenticator.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.GraphSecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/GraphSecretTokenAuthenticator.html)**

### Properties

* **secretTokenAuthenticator**: An instance of SecretTokenAuthenticator that can authenticate an XDI message based on the secret token it contains.

### StaticSecretTokenAuthenticator

This SecretTokenAuthenticator can authenticate an XDI message using a statically configured list of sender addresses and secret tokens.

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
		<property name="secretTokenAuthenticator">
		<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.StaticSecretTokenAuthenticator">
			<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
			<property name="localSaltAndDigestSecretTokens">
			<util:map>
				<entry key="[=]!BDF3.1FB.E70C.3958" value="xdi2-digest:00000000-0000-0000-0000-000000000000:8ae57d7c635e3f14b072850ac9cc88cdf8873661548a0c943eb4840a6fe426766fd4a087019f24467ba96990e5ff55e63111f1eb416981b4cf897cb2f45f57ac" />
			</util:map>
			</property>
		</bean>
		</property>
	</bean>

### GraphSecretTokenAuthenticator

This SecretTokenAuthenticator can authenticate an XDI message using a "secret token graph", which contains sender addresses and secret tokens.

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
		<property name="secretTokenAuthenticator">
		<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.GraphSecretTokenAuthenticator">
			<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
			<property name="secretTokenGraph" ref="registryGraph" />
		</bean>
		</property>
	</bean>
