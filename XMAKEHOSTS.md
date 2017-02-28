NAME
----
xmakehosts - create etc/hosts.xia

DESCRIPTION
-----------

xmakehosts host \[host\] ...

create <code>etc/hosts.xia</code> on the specified hosts & routers

### options:
<dl>
<dt>host ...</dt>
<dd>host(s) to include in the <code>hosts.xia</code> file</dd>

<dt>-h, --help</dt>
<dd>display this help</dd>

<dt>-v, --version</dt>
<dd>display the version number</dd>
</dl>
### example:

xmakehosts host1 router1 example.com 192.168.1.1


### warning:
<code>hosts.xia</code> on the local and specified machines will be overwritten with the new entries

### note:
* XIA must be running and installed in the same location on each machine for this script to work
* names specified on the command line can be IP addresses or resolvable host names
* connections are made via TCP/IP using ssh & scp rather than over XIA