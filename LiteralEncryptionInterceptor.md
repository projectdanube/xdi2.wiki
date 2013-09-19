This [[interceptor|interceptors]] encrypts literals from an incoming XDI message, and decrypts literals in an XDI message result. It invokes an instance of ***LiteralCryptoService*** to perform encryption and decryption. 

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.encryption.LiteralEncryptionInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/LiteralEncryptionInterceptor.html)**
* **[xdi2.messaging.target.interceptor.impl.encryption.LiteralCryptoService](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/LiteralCryptoService.html)**
* **[xdi2.messaging.target.interceptor.impl.encryption.StaticLiteralCryptoService](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/StaticLiteralCryptoService.html)**

### Properties

* **literalCryptoService**: An instance of ***LiteralCryptoService*** that can encrypt literals from an incoming XDI message, and decrypt literals in an XDI message result.

### StaticLiteralCryptoService

This ***LiteralCryptoService*** can perform encryption and decryption using a statically configured AES secret key.

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.encryption.LiteralEncryptionInterceptor">
		<property name="literalCryptoService">
			<bean class="xdi2.messaging.target.interceptor.impl.encryption.StaticLiteralCryptoService">
				<property name="secretKeyString" value="HLEuoqz6NuGR4Ek8wRytgccRvUO5lbXhH9Ox9UGZ2/U=" />
			</bean>
		</property>
	</bean>

### Security Considerations

This interceptor can protect from an attacker that has access to the XDI2 server's [[backend storage|Available backend storage for XDI graphs]] only, but not from an attacker that has full access to the XDI2 server itself.

Furthermore, this interceptor can only encrypt literals, but not the structure of an XDI graph.