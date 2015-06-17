An XDI graph can be stored in various ways. The XDI graph model is due to its nature especially well suited for key/value based stores, such as the Berkeley DB.

A [GraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/GraphFactory.html) is used to instantiate a [Graph](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/Graph.html) object.

### Interfaces and Classes

* **[xdi2.core.impl.memory.MemoryGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/memory/MemoryGraphFactory.html)**: In-memory store
* **[xdi2.core.impl.keyvalue.map.MapKeyValueGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/map/MapKeyValueGraphFactory.html)**: Store based on Java's Map and Set interfaces
* **[xdi2.core.impl.keyvalue.properties.PropertiesKeyValueGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/properties/PropertiesKeyValueGraphFactory.html)**: Store based on .properties files
* **[xdi2.core.impl.keyvalue.bdb.BDBKeyValueGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/keyvalue/bdb/BDBKeyValueGraphFactory.html)**: Berkeley DB based key/value store
* **[xdi2.core.impl.json.memory.MemoryJSONGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/json/memory/MemoryJSONGraphFactory.html)**: In-memory JSON storage
* **[xdi2.core.impl.json.file.FileJSONGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/json/file/FileJSONGraphFactory.html)**: File-based JSON storage
* **[xdi2.core.impl.json.bdb.BDBJSONGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/json/bdb/BDBJSONGraphFactory.html)**: Berkeley DB based JSON storage
* **[xdi2.core.impl.wrapped.file.FileWrapperGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/file/FileWrapperGraphFactory.html)**: XDI graph stored in a text file
* **[xdi2.core.impl.wrapped.url.URLWrapperGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/url/URLWrapperGraphFactory.html)**: XDI graph stored at a URL
* **[xdi2.core.impl.wrapped.classpath.ClasspathWrapperGraphFactory](http://projectdanube.github.com/xdi2/apidocs/xdi2/core/impl/wrapped/classpath/ClasspathWrapperGraphFactory.html)**: XDI graph stored at a Java classpath

### Redis

Also see the [xdi2-redis](http://github.com/projectdanube/xdi2-redis/) project to use the [Redis](http://redis.io/) in-memory key/value store as graph store for XDI2.

### MongoDB

Also see the [xdi2-mongodb](http://github.com/projectdanube/xdi2-mongodb/) project to use the [MongoDB](http://mongodb.org/) document database as graph store for XDI2.

### Zephyr CloudStore [obsolete!]

Also see the [xdi2-zephyr](http://github.com/projectdanube/xdi2-zephyr/) project to use the [Zephyr](http://github.com/airships/zephyr) CloudStore API as graph store for XDI2.

### Ideas for future graph stores

* [Cassandra](http://cassandra.apache.org/) - Scalable, distributed key/value store
* [Voldemort](http://www.project-voldemort.com/) - A distributed key/value storage system
* [PostgreSQL](http://www.postgresql.org/) - Well-established relational database server
* [Riak](http://docs.basho.com/) - Distributed database designed for maximum availability
* [Firebase](https://www.firebase.com/) - Scalable real-time backend
