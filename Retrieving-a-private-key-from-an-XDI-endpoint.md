The [[xdi2-client]] component contains client functionality for retrieving one's private keys, given a Cloud Number, XDI endpoint, and a secret token.

### Interfaces and Classes

* **[xdi2.client.util.XDIClientUtil](http://projectdanube.github.com/xdi2/apidocs/xdi2/client/util/XDIClientUtil.html)**

### Example

For an example, see:

* [[https://github.com/projectdanube/xdi2-example-client/blob/master/src/main/java/xdi2/example/client/RetrievePrivateKey.java]]

### Security Considerations

The ability to download a private key from one's XDI endpoint bears major security risks. The typical use case is for an XDI client to be able to sign or decrypt XDI messages or other data. An alternative is to perform cryptographic operations on an XDI server, using the [[SigningContributor]] or [[DecryptingContributor]].
