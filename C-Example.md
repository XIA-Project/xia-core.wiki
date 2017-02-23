
'''NOTE:''' This is really old!

The code snippets used in this discussion are taken from the file `xia-core/examples.xecho.c`. The example code is a simple echo client using stream sockets.

See the [C API Documentation](http://www.cs.cmu.edu/~xia/api/c/)  for details on each of the function calls.

    #include "Xsocket.h"

    #define STREAM_NAME "www_s.stream_echo.aaa.xia"

    void echo_stream()
    {
        int sock;
        char *dag;
        char buf[2048];
        char reply[2048];
        int ns, nr;

        if ((sock = Xsocket(XSOCK_STREAM)) < 0) {
            printf("error creating socket\n");
            exit(1);
        }

        // lookup the xia service 
        if (!(dag = XgetDAGbyName(STREAM_NAME))) {
            printf("unable to locate: %s\n", STREAM_NAME);
            exit(1);
        }

        if (Xconnect(sock, dag) < 0) {
            printf("can't connect to %s\n", dag);
            Xclose(sock);
            exit(1);
        }

        while(1) {
            printf("\nPlease enter the message (blank line to exit):\n");
            fgets(buf, sizeof(buf), stdin);
            if ((ns = strlen(buf)) <= 1)
                break;
		
            if (Xsend(sock, buf, ns, 0) < 0) {
                printf("error sending message\n");
                break;
            }

            if ((nr = Xrecv(sock, reply, sizeof(reply), 0)) < 0) {
                printf("error receiving message\n");
                break;
            }

            reply[nr] = 0;
            if (ns != nr)
                printf("warning: sent %d characters, received %d\n", ns, nr);
            printf("%s", reply);
        }

        Xclose(sock);
    }

## Prerequisites
Make sure the Xsocket library can be found by including it in your `LD_LIBRARY_PATH`. 
<br/>**NOTE**: Future releases of XIA will install libraries to standard locations and this won't be necessary anymore.

    ln -s xia-core/Xsockets/API/libXsocket.so .
    export LD_LIBRARY_PATH=.

alternately:

    export LD_LIBRARY_PATH=~/xia-core/Xsockets/API


**TODO** - include note about sxockconf.ini file here and in the Python documentation

## Set up the Application

    #include "Xsocket.h"
     ...
    #define STREAM_NAME "www_s.stream_echo.aaa.xia"


All public Xsockets API function declarations, constants, and types are contained in the `Xsockets.h` header file

`STREAM_NAME` is the public name the echo server this application will connect to.

XIA names registered with the name server can currently be any text string, although this may change in the future. By convention they currently follow standard domain naming with slight modifications. 
<br/>`<service-name>.<name>.xia` 
* Service name is not required, but is recommended. It is suggested that a suffix of _s be appended to the service name to denote that it is an SID. This may be useful in the future when other types of XIDs are added.
* Name can be any string, following standard host/domain naming conventions is recommended, but not required.
* the xia top level domain portion of the name is likewise not required, but suggested so that it is easy to distinguish XIA names from regular domain names. 

## Create the socket and connect to the server

    if ((sock = Xsocket(XSOCK_STREAM)) < 0) {
        // error creating socket
    }

    // lookup the xia service 
    if (!(dag = XgetDAGbyName(STREAM_NAME))) {
        // unable to look up service name	
    }

    if (Xconnect(sock, dag) < 0) {
        // unable to connect to service
        Xclose(sock);
    }

The `Xsocket()` call is similar to a standard socket creation call but with fewer parameters. In this case we are creating a stream socket.

`XgetDAGbyName()` performs a similar function as the standard socket `gethostbyname()` or `getaddrinfo()` API calls.

`Xconnect()` is similar to the standard socket `connect()` call. It initiates a connection with a listening server.

## Send and receive data

     while (1) {
        printf("\nPlease enter the message (blank line to exit):\n");
        fgets(buf, sizeof(buf), stdin);
        if ((ns = strlen(buf)) <= 1)
            break;
		
        if (Xsend(sock, buf, ns, 0) < 0) {
            printf("error sending message\n");
            break;
        }

        if ((nr = Xrecv(sock, reply, sizeof(reply), 0)) < 0) {
            printf("error receiving message\n");
            break;
        }

        reply[nr] = 0;
        if (ns != nr)
            printf("warning: sent %d characters, received %d\n", ns, nr);
            printf("%s", reply);
        }


`Xsend()` and `Xrecv()` are identical to the standard socket `send()` and `recv()` except that they work on Xsockets.

## Shut down cleanly

    Xclose(sock);
    free(dag);

Because XIA uses Click as its transport, it is important to close the socket on application exit, otherwise the socket state will be left open in the click process.

dag is a block of memory allocated by the `XgetDAGbyName()` API and should be freed when no longer needed.