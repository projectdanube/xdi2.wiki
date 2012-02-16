Basic implementation of the graph model.

Interfaces related to the graph model:

    **xdi2.core.Graph**: XDI graph interface
    **xdi2.core.ContextNode**: XDI context node interface
    **xdi2.core.Relation**: XDI relation interface
    **xdi2.core.Literal**: XDI literal interface

Store implementations:

    **xdi2.core.impl.memory**: In-memory store
    **xdi2.core.impl.keyvalue.map**: Store based on Java's Map and Set interfaces
    **xdi2.core.impl.keyvalue.properties**: Store based on .properties files
    **xdi2.core.impl.keyvalue.bdb**: Berkeley DB based store

Other functionality:

    **xdi2.core.xri3**: XRI 3.0 syntax parser
    **xdi2.core.io**: (De-)serialization of XDI graphs
    **xdi2.core.util**: Various XDI relation tools
