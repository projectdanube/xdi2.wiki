Most of the functionality of the [[xdi2-core]] component requires an XRI parser to validate XDI statements and addresses, and to decompose them into their parts. A number of different parsers are available to do this job.

### Interfaces and Classes

* **[xdi2.core.syntax.ParserRegistry](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/syntax/ParserRegistry.html)**: A registry that holds the currently used XRI parser.
* **[xdi2.core.syntax.apg.APGParser](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/syntax/apg/APGParser.html)**: A parser based on the recursive-descent APG parser generator.
* **[xdi2.core.syntax.aparse.AParseParser](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/syntax/aparse/AParseParser.html)**: A parser based on the aParse parser generator.
* **[xdi2.core.syntax.manual.ManualParser](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/syntax/manual/ManualParser.html)**: A parser implemented manually in pure Java.

### Specifying a parser

XDI2 can be programmatically configured to use a certain parser:

	XDI3ParserRegistry.getInstance().setParser(new XDI3ParserManual());

This can also be accomplished in the **applicationContext.xml** configuration file of the [[xdi2-transport-http]] component. (See [[Configuration files]] for a description of this and other files):

	<bean class="xdi2.core.syntax.ParserRegistry" factory-method="getInstance">
		<property name="parser">
			<bean class="xdi2.core.syntax.apg.ManualParser" />
		</property>
	</bean>

### Considerations

The **ManualParser** is the default and most efficient. It is not directly based on the XDI ABNF. The **APGParser** and **AParseParser** are based on the XDI ABNF and are less efficient, but may be more correct and useful for debugging purposes.

### See also

* [XdiAbnf](https://wiki.oasis-open.org/xdi/XdiAbnf) on the OASIS XDI TC wiki