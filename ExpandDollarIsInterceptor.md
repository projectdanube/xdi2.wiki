This [[interceptor|interceptors]] checks for $is relational statements in the result of an operation. For each such statement, it creates a $get operation and feeds it into a "child" processing loop.

### Interfaces and Classes

* **[xdi2.messaging.target.interceptor.impl.ExpandDollarIsInterceptor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/interceptor/impl/ExpandDollarIsInterceptor.html)**

### Properties

* (none)

### Example Spring Bean

	<bean class="xdi2.messaging.target.interceptor.impl.ExpandDollarIsInterceptor" />
