This [[contributor|Contributors]] can generate key pairs and symmetric keys in a target graph.

This is useful in conjunction with the [[AuthenticationSignatureInterceptor]].

### Interfaces and Classes

* **[xdi2.messaging.target.contributor.impl.keygen.GenerateKeyContributor](http://projectdanube.github.com/xdi2/apidocs/xdi2/messaging/target/contributor/impl/keygen/GenerateKeyContributor.html)**

### Example Spring Bean

	<bean class="xdi2.messaging.target.contributor.impl.keygen.GenerateKeyContributor" />

### Example XDI operation

	[=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24[$msg]!1$do/$do<$key>/([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)$aes$256<$key>

### Example XDI graph after operation

	([=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24)$aes$256<$key>&/&/"8ex0XLiN99vfDKAK3xgr9OFI30zo7LuVLXXOc6yJ1Js="

### Supported Key Algorithms

* RSA
* DSA
* AES
