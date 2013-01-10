
The code below is a simple datagram echo server and can be found in the XIA distribution as `~/xia-core/examples/p_echo`. For simplicity, this example does minimal error checking. A real application should check the return codes of the Xsocket calls.

**TODO** add description of using the xsockconf.ini file!

See the [Python API Documentation](http://www.cs.cmu.edu/~xia/api/python/) for details on each of the function calls.


    from xsocket import *
    import sys

    SID = "SID:0f00000000000000000000000000000000001777"
    NAME = "www_s.dgram_echo.aaa.xia"

    try:
        sock = Xsocket(XSOCK_DGRAM)

        (ad, hid) = XreadLocalHostAddr(sock)
        dag = "RE %s %s %s" % (ad, hid, SID) 
        XregisterName(NAME, dag)
        Xbind(sock, dag)

        while (1):
            print "waiting for data"
            (data, cdag) = Xrecvfrom(sock, 8192, 0)
            print "received %d bytes from client" % (len(data))
            Xsendto(sock, data, 0, cdag)

            Xclose(sock)

    except:
        print "socket error"


## Prerequisites
Make sure Python can find libxsocket.so by including it in your LD_LIBRARY_PATH. 
<br/>NOTE: Future releases of XIA will install libraries to standard locations and this won't be necessary anymore.

    ln -s xia-core/Xsockets/API/libXsocket.so .
    export LD_LIBRARY_PATH=.

alternately:

    export LD_LIBRARY_PATH=~/xia-core/Xsockets/API


## Import the Xsocket API

    from xsocket import *
    import sys

## Define the application name and address
Define the SID we will register with the name server. The SID is a 40 character identifier and should be unique to avoid collisions with other applications.  The `xia-core/tools/xidgen` application can be used to create unique identifiers.

XIA names registered with the name server can currently be any text string, although this may change in the future. By convention they currently follow standard domain naming with slight modifications. 
`<service-name>.<name>.xia` 

* Service name is not required, but is recommended. It is suggested that a suffix of _s be appended to the service name to denote that it is an SID. This may be useful in the future when other types of XIDs are added.
* Name can be any string, following standard host/domain naming conventions is recommended, but not required.
* the xia top level domain portion of the name is likewise not required, but suggested so that it is easy to distinguish XIA names from regular domain names.
<br />
<pre>
SID = "SID:0f00000000000000000000000000000000001777"
NAME = "www_s.dgram_echo.aaa.xia"
</pre>

## Create the socket
The Xsocket call is similar to a standard socket creation call but with fewer parameters. In this case we are creating a stream socket.
<pre>
try:
	sock = Xsocket(XSOCK_DGRAM)
</pre>

## Bind the socket to a SID and register a name so clients can connect to us
Future releases of XIA will include APIs for manipulating DAGs, but the current release requires the developer to do the work of creating the DAG.

* Get the AD and HID of our host
* Create a DAG using the AD, HID, and SID generated from above
* Register the DAG with the XIA name server using the name selected above.
* Bind the DAG to the socket just created so that it can accept connections
<pre>
	(ad, hid) = XreadLocalHostAddr(sock)
	dag = "RE %s %s %s" % (ad, hid, SID) 
	XregisterName(NAME, dag)
	Xbind(sock, dag)
</pre>

## Send and receive data
Xrecvfrom returns a tuple containing the data received and the DAG of the sender. The DAG will be used to send data back to the correct address.

NOTE: the flags parameter of both Xrecvfrom and Xsendto are currently not used and should always be set to 0.

<pre>
	while (1):
		print "waiting for data"
		(data, cdag) = Xrecvfrom(sock, 8192, 0)
		print "received %d bytes from client" % (len(data))
		Xsendto(sock, data, 0, cdag)
</pre>

## Close the socket
Because XIA uses Click as its transport, it is important to close the socket on application exit, otherwise the socket state will be left open in the click process.
<pre>
	Xclose(sock)

except:
	print "socket error"
</pre>