This [[interceptor|interceptors]] encrypts literals in an incoming XDI message, and decrypts literals in the XDI message result. It invokes an instance of ***LiteralCryptoService*** to perform encryption and decryption. 

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.encryption.LiteralEncryptionInterceptor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/LiteralEncryptionInterceptor.html)**
* **[xdi2.messaging.target.interceptor.impl.encryption.LiteralCryptoService](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/LiteralCryptoService.html)**
* **[xdi2.messaging.target.interceptor.impl.encryption.StaticLiteralCryptoService](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/encryption/StaticLiteralCryptoService.html)**

### Properties

* **literalCryptoService**: An instance of ***LiteralCryptoService*** that can encrypt literals in an incoming XDI message, and decrypt literals in the XDI message result.

### StaticLiteralCryptoService

This ***LiteralCryptoService*** can perform encryption and decryption using a statically configured AES secret key.

#### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.encryption.LiteralEncryptionInterceptor">
		<property name="literalCryptoService">
			<bean class="xdi2.messaging.target.interceptor.impl.encryption.StaticLiteralCryptoService">
				<property name="secretKeyString" value="KddSQREWXVB5oUcmcDPpLg==" />
			</bean>
		</property>
	</bean>

### Security Considerations

TODO