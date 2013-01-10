==How To Write Applications==
XIA Sockets (Xsockets) are designed to be as similar as possible to the standard socket API to make porting code as easy as possible. Although addressing and the underlying network are different, they provide stream and datagram protocols that are similar to TCP and UDP style sockets.

===API Overview===
See the  [[XIA_Prototype_Overview]] for more information on XIA in general and the C/C++ API  [http://www.cs.cmu.edu/~xia/api/c Documentation] for a general overview of the API.

The Xsockets API was designed to be as similar as possible to the standard socket library to make porting applications easier. It provides 4 socket types:
* XSOCK_STREAM: similar to TCP style sockets
* XSOCK_DGRAM: similar to UDP style sockets
* XSOCK_RAW: similar to the raw sockets used in ping and traceroute
* XSOCK_CHUNK: a new socket type used for content such as video

'''Differences from standard sockets'''
* Naming and Addressing: XIA does not use IP addresses, it instead uses [Directed acyclic graphs | http://en.wikipedia.org/wiki/Directed_acyclic_graph] to specify destinations. '''TODO''' we need a link to a description of DAGs, HIDs, ADs, etc...
* The Xsockets API does not implement non-blocking sockets in the current release. However, because the xsocket identifier is a standard socket, the normal <code>poll</code> and <code>select</code> functions can be used to provide similar behavior.

===API Documentation===
* C/C++ API  [http://www.cs.cmu.edu/~xia/api/c Documentation]
* Python API  [http://www.cs.cmu.edu/~xia/api/python Documentation]

==How To Write XIA Applications==

* [[Python Example]]
* [[C Example]]
