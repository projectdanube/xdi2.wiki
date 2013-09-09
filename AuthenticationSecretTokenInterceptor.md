This [[interceptor|interceptors]] looks for a secret token on an incoming XDI message, and invokes an instance of ***SecretTokenAuthenticator*** to authenticate the message.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/AuthenticationSecretTokenInterceptor.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.SecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/SecretTokenAuthenticator.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.StaticSecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/StaticSecretTokenAuthenticator.html)**
* **[xdi2.messaging.target.interceptor.impl.authentication.secrettoken.GraphSecretTokenAuthenticator](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/authentication/secrettoken/GraphSecretTokenAuthenticator.html)**

### Properties

* **secretTokenAuthenticator**: An instance of ***SecretTokenAuthenticator*** that can authenticate an XDI message based on the secret token it contains.

### StaticSecretTokenAuthenticator

This ***SecretTokenAuthenticator*** can authenticate an XDI message using a statically configured list of sender addresses and secret tokens in digest form.

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
		<property name="secretTokenAuthenticator">
			<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.StaticSecretTokenAuthenticator">
				<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
				<property name="localSaltAndDigestSecretTokens">
					<util:map>
						<entry key="[@]!:uuid:0baea650-823b-2475-0bae-a650823b2475" value="xdi2-digest:00000000-0000-0000-0000-000000000000:a7292f2347aef29a9e4c05d35764019106143a339b6e9bb39faee53103e1d6f55e49213d77d16a326a91bab0fc6885779d04e2e4470125720860cf54f872b3bb" />
					</util:map>
				</property>
			</bean>
		</property>
	</bean>

### GraphSecretTokenAuthenticator

This ***SecretTokenAuthenticator*** can authenticate an XDI message using a "secret token graph", which contains sender addresses and secret tokens in digest form. This "secret token graph" may be the same as the "registry graph" of the [[RegistryGraphMessagingTargetFactory]].

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.AuthenticationSecretTokenInterceptor">
		<property name="secretTokenAuthenticator">
			<bean class="xdi2.messaging.target.interceptor.impl.authentication.secrettoken.GraphSecretTokenAuthenticator">
				<property name="globalSalt" value="00000000-0000-0000-0000-000000000000" />
				<property name="secretTokenGraph" ref="registryGraph" />
			</bean>
		</property>
	</bean>

#### Example Secret Token Graph

	([=]!BDF3.1FB.E70C.3958!1111)$digest$secret<$token>&/&/"xdi2-digest:00000000-0000-0000-0000-000000000000:aa329d21a2152652bdcf4044b3ae802ca50ee54f97347aad6ccca168c64a3cb3bcd982e1144d5d8cd9ce199ce2b138c068813fd94465a0780fde0bf1fe1343a0"
	([=]!BDF3.1FB.E70C.3958!2222)$digest$secret<$token>&/&/"xdi2-digest:00000000-0000-0000-0000-000000000000:22cf5e40d7fb3eb9ae8c07152935ca2f7951a47997bd0c468bf61003151bd47fd18b02d93fdf439ad3ed0a0d2bc277b313c88a2c77eb20b0cdd0fb3f904b6325"

### Security Considerations

Both the ***StaticSecretTokenAuthenticator*** and the ***GraphSecretTokenAuthenticator*** store secret tokens in a digest form, and they use a "global salt" as well as individual "local salts" in the digest algorithm. The "global salt" is part of the ***SecretTokenAuthenticator*** configuration, and the "local salts" are stored alongside the digests. All salts are UUIDs. The digest algorithm is as follows:

	digest_secret_token = SHA-512 ( global_salt + ":" + local_salt + ":" + SHA-512 ( global_salt + ":" + base64 ( secret_token ) ) )

The ***StaticSecretTokenAuthenticator*** is primarily meant for simple use cases. The ***GraphSecretTokenAuthenticator*** is more secure, since it stores the "global salt" separately from the "local salts".