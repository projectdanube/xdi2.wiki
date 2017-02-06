XDI containers that can be deployed in servers to respond to XDI messages [.jar] 

### Topics

* [[Introduction to XDI messaging containers]]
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
* [[Error handling]]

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
