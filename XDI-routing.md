**XDI routing** fulfills a similar purpose as routing in an IP network. Given a target XDI peer root such as ***(+!:uuid:0000)***, XDI routing can determine the best way to send XDI messages to this target.

The input of XDI routing is an XDI peer root.

The output of XDI routing is an instance of [[XDIClient]], which can be used to send XDI messages.

During the XDI routing process, the following

In XDI2, XDI routing is implemented by a number of interfaces, which 

### Interfaces and Classes

* **[xdi2.agent.XDIAgent](http://projectdanube.github.com/xdi2/apidocs/xdi2/agent/routing/XDIAgent.html)**
* **[xdi2.agent.routing.XDIAgentRouter](http://projectdanube.github.com/xdi2/apidocs/xdi2/agent/routing/XDIAgentRouter.html)**
* **[xdi2.client.XDIClientRoute](http://projectdanube.github.com/xdi2/apidocs/xdi2/client/XDIClientRoute.html)**
