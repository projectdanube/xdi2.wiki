An XDI server exposing XDI endpoints that can process incoming XDI messages [.war] 

### Topics

* [[Configuration of static XDI messaging targets]]
* [[Configuration of dynamic XDI messaging targets]]

### Running with Maven/Jetty

    cd server
    mvn jetty:run

Then (with default configuration) XDI endpoints are available at:

    http://localhost:8080/xdi/mem-graph/
    http://localhost:8080/xdi/bdb-graph/
    http://localhost:8080/xdi/file-graph/
