XDI containers that can be deployed in servers to respond to XDI messages [.jar] 

### Topics

* [[Messaging containers]]
* [[Interceptors]]
* [[Contributors]]
* [[Error handling]]

### Components

* [[Messaging containers]]
  * [[GraphMessagingContainer]]
* [[Interceptors]]
  * [[BootstrapInterceptor]]
  * [[ReadOnlyInterceptor]]
  * [[FromInterceptor]]
  * [[ToInterceptor]]
  * [[VariablesInterceptor]]
  * [[RefInterceptor]]
  * [[AuthenticationSecretTokenInterceptor]]
  * [[AuthenticationSignatureInterceptor]]
  * [[LinkContractInterceptor]]
  * [[MessagePolicyInterceptor]]
  * [[LiteralEncryptionInterceptor]]
* [[Contributors]]
  * [[GenerateDigestSecretTokenContributor]]
  * [[GenerateKeyContributor]]
  * [[ProxyContributor]]

### Maven Dependency

	<dependency>
		<groupId>xdi2</groupId>
		<artifactId>xdi2-messaging</artifactId>
		<version>${xdi2-version}</version>
		<scope>compile</scope>
	</dependency>

### Examples

For examples, see the following Github repository:

* [[https://github.com/projectdanube/xdi2-example-messaging]]
