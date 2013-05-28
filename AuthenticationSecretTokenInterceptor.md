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
				<property name="globalSalt" value="da51af8e-bb8f-4cea-9db5-19e98e13a195" />
				<property name="localSaltAndDigestSecretTokens">
					<util:map>
						<entry key="[=]!BDF3.1FB.E70C.3958" value="xdi2-digest:f6277390-27b2-41af-a49d-8e326e0e4b8e:0196674229e41c2d2406f7abb37009ce218f2cfe1027b573fb799ffc15c0173194e2d352b43e24b58d491a9aeee88acd9483d1865340c8ab7fb7315d5508e0e2" />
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
				<property name="globalSalt" value="dad4ffda-6e9d-4ecb-b6ca-581f4605e51a" />
				<property name="secretTokenGraph" ref="registryGraph" />
			</bean>
		</property>
	</bean>

#### Example Secret Token Graph

(=markus)/$ref/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)


### Security Considerations

Both the ***StaticSecretTokenAuthenticator*** and the ***GraphSecretTokenAuthenticator*** store secret tokens in a digest form, and the use a "global salt" as well as individual "local salts" in the digest algorithm. The "global salt" is part of the ***SecretTokenAuthenticator*** configuration, and the "local salts" are stored alongside the digests. All salts are UUIDs. The digest algorithm is as follows:

	digest_secret_token = SHA-512 ( global_salt + ":" + local_salt + SHA-512 ( global_salt + ":" + base64 ( secret_token ) ) )