An XDI graph can be stored in various ways. The XDI graph model is due to its nature especially well suited for key/value based stores, such as the Berkeley DB.

A [GraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/GraphFactory.html) is used to instantiate a [Graph](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/Graph.html) object.

### Interfaces and Classes

* **[xdi2.core.impl.memory.MemoryGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/memory/MemoryGraphFactory.html)**: In-memory store
* **[xdi2.core.impl.keyvalue.map.MapGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/map/MapGraphFactory.html)**: Store based on Java's Map and Set interfaces
* **[xdi2.core.impl.keyvalue.properties.PropertiesGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/properties/PropertiesGraphFactory.html)**: Store based on .properties files
* **[xdi2.core.impl.keyvalue.bdb.BDBGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/bdb/BDBGraphFactory.html)**: Berkeley DB based key/value store
* **[xdi2.core.impl.json.memory.MemoryJSONGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/json/memory/MemoryJSONGraphFactory.html)**: In-memory JSON storage
* **[xdi2.core.impl.json.file.FileJSONGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/json/file/FileJSONGraphFactory.html)**: File-based JSON storage
* **[xdi2.core.impl.wrapped.file.FileGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/file/FileGraphFactory.html)**: XDI graph stored in a text file
* **[xdi2.core.impl.wrapped.url.URLGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/url/URLGraphFactory.html)**: XDI graph stored at a URL
* **[xdi2.core.impl.wrapped.classpath.ClasspathGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/classpath/ClasspathGraphFactory.html)**: XDI graph stored at a Java classpath

### Zephyr CloudStore

Also see the [xdi2-zephyr](http://github.com/projectdanube/xdi2-zephyr/) project to use the [Zephyr](http://github.com/airships/zephyr) CloudStore API as backend storage for XDI2.

### Redis

Also see the [xdi2-redis](http://github.com/projectdanube/xdi2-redis/) project to use the [Redis](http://redis.io/) in-memory key/value store as backend storage for XDI2.

### Ideas for future backend storage mechanisms

* [Cassandra](http://cassandra.apache.org/) - Scalable, distributed key/value store
* [Voldemort](http://www.project-voldemort.com/) - A distributed key/value storage system
* [PostgreSQL](http://www.postgresql.org/) - Well-established relational database server
* [Riak](http://docs.basho.com/) - Distributed database designed for maximum availability
* [Firebase](https://www.firebase.com/) - Scalable real-time backend
