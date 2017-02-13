NAME
----

xmakehosts - create etc/hosts.xia [ ]()

DESCRIPTION
-----------

xmakehosts host \[host\] ...

create etc/hosts.xia on the specified hosts & routers [ ]()

### options:

host

host(s) to include in the hosts.xia file

**-h**, **--help**

display this help

**-v**, **--version** display the version number

[ ]()

### example:

xmakehosts host1 router1 [www.example.com](http://www.example.com)
192.168.1.1

[ ]()

### warning:

hosts.xia on the local and specified machines will be overwritten with
the new entries

[ ]()

### note:

XIA must be running and installed in the same location on each machine
for this script to work

names specified on the command line can be IP addresses or resolveable
host names

Connections are made via TCP/IP using ssh & scp rather than over XIA