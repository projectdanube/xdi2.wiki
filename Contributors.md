Contributors are an important concept of the [[xdi2-messaging]] and [[xdi2-server]] components. They are used as an extensibility mechanism to provide additional data on top of a [[messaging target|messaging targets]]. Unlike [[interceptors]], they typically cover only a part of the addressing space of an XDI endpoint. For example, this can be used to fetch certain data from an external data source rather than from a local store.

### Implementation and Use of Contributors

Unlike [[messaging targets]] and [[interceptors]], whose functionality is typically the same or very similar across an entire local graph, contributors are more specialized and apply only to a certain part of the local graph, e.g. a single entity or attribute.

### Interfaces and Classes

* **[xdi2.messaging.target.contributor.Contributor](http://peacekeeper.github.com/xdi2/apidocs/xdi2/messaging/target/contributor/Contributor.html)**: Contributor interface.