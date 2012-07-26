An XDI server exposing XDI endpoints that can receive and process incoming XDI messages [.war] 

### Topics

* [[The XDI server]]
* [[Configuration files]]
* [[Configuring static XDI messaging targets]]
* [[Configuring dynamic XDI messaging targets]]

### Quickstart

    cd server
    mvn jetty:run

Then (with default configuration) XDI endpoints are available at:

    http://localhost:8080/xdi/mem-graph/
    http://localhost:8080/xdi/bdb-graph/
    http://localhost:8080/xdi/file-graph/
