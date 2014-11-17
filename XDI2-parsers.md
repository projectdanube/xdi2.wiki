Most of the functionality of the [[xdi2-core]] component requires an XRI parser to validate XDI statements and addresses, and to decompose them into their parts. A number of different parsers are available to do this job.

### Interfaces and Classes

* **[xdi2.core.xri3.parser.XDI3ParserRegistry](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/xri3/parser/XDI3ParserRegistry.html)**: A registry that holds the currently used XRI parser.
* **[xdi2.core.xri3.parser.apg.XDI3ParserAPG](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/xri3/parser/apg/XDI3ParserAPG.html)**: An XRI parser based on the recursive-descent APG parser generator.
* **[xdi2.core.xri3.parser.aparse.XDI3ParserAParse](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/xri3/parser/aparse/XDI3ParserAParse.html)**: An XRI parser based on the aParse parser generator.
* **[xdi2.core.xri3.parser.manual.XDI3ParserManual](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/xri3/parser/manual/XDI3ParserManual.html)**: An XRI parser implemented manually in pure Java.

### Specifying a parser

XDI2 can be programmatically configured to use a certain parser:

	XDI3ParserRegistry.getInstance().setParser(new XDI3ParserManual());

This can also be accomplished in the **applicationContext.xml** configuration file of the [[xdi2-transport-http]] component. (See [[Configuration files]] for a description of this and other files):

	<bean class="xdi2.core.xri3.parser.XDI3ParserRegistry" factory-method="getInstance">
		<property name="parser">
			<bean class="xdi2.core.xri3.parser.apg.XDI3ParserManual" />
		</property>
	</bean>

### See also

* [XdiAbnf](https://wiki.oasis-open.org/xdi/XdiAbnf) on the OASIS XDI TC wiki