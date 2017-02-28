NAME
----
xmodified - copy modified XIA source files to another host

DESCRIPTION
-----------
xmodified host \[host\] ...

copies all new and modified source files to the specified machines

### options:
<dl>
<dt>host</dt>
<dd>copy files to the specified host(s)</dd>

<dt>-h, --help</dt>
<dd>display this help</dd>

<dt>-v, --version</dt>
<dd>display the version number</dd>

### example:
xmakehosts host1 router1 example.com 192.168.1.1

### requirements:
The parallel-scp package must be installed.

### note:
* XIA must be installed in the same location on each machine for this script to work.
* Names specified on the command line can be IP addresses or resolvable host names.
* Connections are made via TCP/IP using parallel-ssh & parallel-scp rather than over XIA.