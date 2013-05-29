The [XSockets API](http://xia.cs.cmu.edu/api/c) provides an interface similar to the standard socket API where usually the only difference is adding 'X' to the beginning of the function name. The API has been made as similar as possible to make it easy for network developers to create new programs, however the differences can be a hinderance particularly when porting existing code. To ease this transition, an interposition library has been created that will let nearly unmodified code run over an XIA network. The library is written so that an application such as a proxy can perform network I/O using XIA and IPv4 type connections at the same time.

Currently the inperpostion library is an an alpha state and has not been merged to the master XIA branch. It can be found in the [develop branch](https://github.com/XIA-Project/xia-core/tree/develop). Feedback on its usefulness and any problems or suggestions for improvement are apreciated and should be sent to <xia-users-help@cs.cmu.edu>.

## How Does It Work?
`xwrap.so` is a shared library object this is loaded into the process space via `LD_PRELOAD` before the standard C libraries, allowing it to replace the standard function calls. Each wrapped function checks the function parameters (usually the file descriptor) to determine if the call should be redirected to the Xsockets API, or if can be passed through to the default API.

* The `socket()` call examines the family parameter for the value AF_XIA and if found, creates an Xsocket rather than a standard one.

* I/O functions that take a file descriptor check to see if the descriptor is associated with an Xsocket. If so, the call is redirected to the appropriate XIA API. If not, it's handled normally.

* I/O functions that take a FILE* use the `fileno` API to get the underlying file descriptor and then perform the same test as above. Although using these fuctions with sockets is a poor idea, older code such as the linux ftp source does makes use of them for socket I/O.  

* The `getaddrinfo(name, service, hints, result)` is more complex as it may not contain any identifying information in its parameters.
	* If a hints structure is passed in, it is checked for the vaule of `ai_family`. If AF_XIA is specified,  the lookup will be done against XIA. If AF_UNSPEC, XIA will first be checked and if the name lookup fails, the code falls back to a normal lookup. Any other value in the family field causes the XIA lookup to be skipped.
	* If hints structure is not present, or the family is AF_UNSPEC, the service parameter is checked if specified. If the servicde string looks like part of a DAG, the lookup will be done against XIA. Otherwise it falls back to the standard getaddrinfo call.
	* If no determination can be made on which type of lookup to perform, the `Xgetaddrinfo` fucntion will be tried first, and if it fails, will fall back to the standard lookup.

### What Is Supported
See the list of supported functions at the end of this wiki page.
* All of the tradtional socket APIs such as `socket`, `bind`, `connect`, `send`, and `setsockopt` have direct XIA analogs and use a simple remapping.
* Other functions taking a file descriptor such as `read`, `write`, `readv` and even `dprintf` are implemented such that they go through the XIA `Xsend` and `Xrecv` APIs.
* Functions that take a FILE* such as `fread`, `gets` and `fputc` are also mapped to the `Xsend` and `Xrecv` functions under the covers. These APIs are more likely to be used in very old socket programs such as ftp. The use of them is not recommended in new code.
* `getaddrinfo` is supported for name lookups.

### What Isn't Supported
See the list of non-supported functions at the end of this wiki page.
* The largest problem in porting applications are those that use the depricated `gethostbyname` and `gethostbyaddr` APIs. There was no clean way to remap these IPv4-centric calls to return the much larger DAGs used by XIA. Name resolution should either be done via the XIA functions such as `XgetDAGbyName` or should use the standard name resolution API [`getaddrinfo`]("http://man.cx/getaddrinfo(3)"). 
* Because there is no comparable socket type in the standard library, applications that use content chunks must use the Xsocket API. However, the interposition library can still be used in the same app for stream and datagram connections.

### Issues
* The `fclose()` does not currently remap correctly. However, its unlikely that this will be used with a socket.
* XIA doesn't currently have support for dup'ing a socket. 
* XIA has minimal support for raw sockets. Using this library with something like `ping` won't work.
* When forking a child process, programs frequently close the sockets used by the parent. Because of how XIA currently works, this will also cause the parent's socket state to be torn down. This is an issue in the current XIA implementation and will be fixed in a future release. For now, it is better to leave the socket open in the child process.
* Functions such as `recvfrom` or `connect` take optional parameters for a sockaddr pointer and a size pointer. The size value passed in specifies how large the memory pointed to by the sockaddr pointer is. Most programs initialize this value to `sizeof(struct sockaddr)`, but this will cause a problem in XIA applications. Because of the possible complexity of the DAG, a `sockaddr_x` is several times larger than a normal sockaddr and the wrapper will generate an error if there is not enough room.
* Because of the way that the XSockets API communicates with Click, and because there is not a native remapping it is possible particularly with functions that take a FILE* that the behavior from the wrapped program differs from how it works natively. A larger sampling of applications will be needed before we can determine if this is a real issue. This is more likely to be a problem when porting old code than it is with newly written programs.

## Usage

### Writing / Porting Your Application

Example code for a simple http server is available [here](https://github.com/XIA-Project/xia-core/tree/develop/applications/tinyhttpd)

Although we have tried to eliminate code changes for XIA, some modifications to the source code must be made. Applications that need to use content chunks require more extensive changes and are probably better off being ported to use the Xsockets API.

Aside from including the xia.h header file when needed and the changes mentioned below, no other changes to the source code or Makefile are required. 

The [`socket()`](http://man7.org/linux/man-pages/man2/socket.2.html) function call must be modified to specify the XIA family. Programs that need to operate as a standard sockets applicatiton, or in dual mode should use a command line switch or other method to determine the socket family.

    #include "xia.h"
    .
    .
    .
    // SOCK_STREAM, SOCK_DGRAM, SOCK_RAW may be used here
    fd = socket(AF_XIA, SOCK_STREAM, 0);

Use the family type AF_UNSPEC rather than AF_INET where possible to allow existing code to interact with correctly with XIA. In code supporting supporting multiple families such as AF_INET and AF_INET6, an extra case will need to be added for AF_XIA.

    switch(family) {
      case AF_INET:
        break;
      case AF_INET6:
        break;
      case AF_XIA:
        break;
    }

Any code using the `getXbyY` style of name lookups should be modified to use getaddrinfo. This will probably be the most troublesome change required.	

Calls to getaddrinfo may need one or more of the following changes to work correctly with Xsockets.

    // when passing a hints structure to getaddrinfo
    struct addrinfo hints;

    // use AF_UNSPEC instead of hardcoding the family type
    // AF_XIA may be used if the code is only going to run on an XIA network
    hints.ai_family = AF_UNSPEC;

    // set the service pointer to NULL. Some code may try to specify a standard 
    // service such as "ftp". The Xsockets implementation of getaddrinfo won't 
    // handle this correctly.
    // if the service pointer looks like an XID (SID:1234...ffff) it will be 
    // appended to the DAG returned by the name lookup
    getaddrinfo(name, NULL, &hints, &result);

The XIA sockaddr structure is much larger than a standard sockaddr, so calls such as connect or recvfrom that want the peer information won't work correctly if the calling application uses sizeof(sockaddr) to allocate space. Modifications will be needed to pass in a larger block of memory. Additionally, programs that use the returned information will probably need changes to the code that inspects the address as the fields in a sockaddr_x are different than a sockaddr_in.

    // change from
    struct sockaddr sa;
    unsigned size = sizeof(struct sockaddr);
    rc = connect(fd, &sa, &size);

    // to
    #include "xia.h"

    sockaddr_x sa;
    unsigned size = sizeof(sockaddr_x);
    rc = connect(fd, &sa, &size);
    

### Running Your Application

A script (`xwrap`) is provided to simplify launching your application with the interposition library. It sets the appropriate environment variables and then launches the application with the `xwrap.so` injected and loaded before the standard libraries. `xwrap` can be found in the `xia-core/bin/` directory.

	xwrap myapp myapp_arguments
	
`xwrap` provides several command line switches for generating log messages that can be useful when porting your application.

	xwrap [-tixwv] [-o <logfile>] cmd
		-t log a message when entering every wrapped API call
		-i log informative messages
		-x log XIA related messages
		-w log warnings and errors
		-v log everything (same as -tixw)
		-o <logfile> log to the specified file instead of stderr

* The `-t` switch is useful when first looking at an applicaiton to see what function calls are used. However messages are logged whether the API is called with a socket or a file in cases such as the `write` API.
* The `-i` switch causes the wrapper to log informative and debug messages. These are generally more useful for the development of the wrapper than applicaitons using it.
* The `-x` switch logs a message whenever an API call is redirected to the Xsocket API. In some instances, it will also log a message when the XIA API isn't used. This switch can be quite useful for debugging problems.
* The `-w` switch logs warnings and errors. Error messages will be logged from API calls such as `gethostbyname` that are not supported by the interposition library. It will also log error messages in cases such as having the incorrect size for the sockaddr structure.
  	
  
## Wrapped APIs
* accept
* accept4
* bind
* close
* connect
* dprintf
* fclose
* fcloseall
* fcntl
* fgetc
* fgets
* fputc
* fputs
* fread
* freeaddrinfo
* fwrite
* gai_strerror
* getaddrinfo
* getc
* getline
* getpeername
* getsockname
* getsockopt
* listen
* putc
* puts
* read
* readv
* recv
* recvfrom
* send
* sendto
* setsockopt
* socket
* socketpair
* vdprintf
* write
* writev
   
## Wrapped For Inforamtion Only
The functions below are not either not supported by XIA, or don't provide enough information in their parameters to allow them to be mapped to a corresponding XIA function. However they have been wrapped so that log messages can be generated to indicate that porting issues may be present.

* dup (the dup* functions require changes to the underlying XIA Click code and won't work correctly at this time)
* dup2
* dup3
* endhostent
* endnetent
* endnetgrent
* endprotoent
* endservent
* getdomainname
* gethostbyaddr
* gethostbyaddr_r
* gethostbyname
* gethostbyname2
* gethostbyname2_r
* gethostbyname_r
* gethostent
* gethostent_r
* gethostid
* gethostname
* getnameinfo
* getnetbyaddr
* getnetbyaddr_r
* getnetbyname
* getnetbyname_r
* getnetent
* getnetent_r
* getnetgrent
* getnetgrent_r
* getprotobyname
* getprotobyname_r
* getprotobynumber
* getprotobynumber_r
* getprotoent
* getprotoent_r
* getservbyname
* getservbyname_r
* getservbyport
* getservbyport_r
* getservent
* getservent_r
* ioctl
* innetgr
* recvmsg (could be ported, but seems obscure enough to skip for now)
* sendmsg (same as recvmsg)
* setdomainname
* sethostent
* sethostid
* sethostname
* setnetent
* setnetgrent
* setprotoent
* setservent
* shutdown (XIA) currently has no support for this feature
* sockatmark (XIA has no OOB data in the current version)
    
## Non-Wrapped Functions
the interposition library does not wrap any function using a file descriptor or `FILE*` that doesn't make sense in the context of a socket. For instance, fseek and rewind won't work with a socket, so there's no sense wasting effort capturing them. Additionally I/O functions such as gets or putchar are not handled even though fgets and fputc are. It seems very unlikely that an application would dup a socket onto stdin/stdout

Two functions that are used with sockets, `select` and `poll` are also not wrapped at this time. Because of the way Xsockets work, there's no need for an XIA version of them at this time. XIA code just uses them normally. This may change at some point in the future.