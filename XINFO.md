NAME
----

xinfo - dump system information [ ]()

DESCRIPTION
-----------

capture all XIA system info to a file [ ]()

### options:
<dl>
<dt>-h, --help</dt>
<dd>display this help</dd>

<dt>-v, --version</dt>
<dd>display the version number</dd>
</dl>

### sources:
* list of running XIA processes
* syslog entries from click and the XIA daemons
* list of network interfaces
* output from xdag, log, xroute, xnetstat, & psx commands
* config files from etc & etc/click
* list of files in the key directory
* list of cached chunks

### output:

<code>xia-&lt;hostname&gt;-&lt;date&gt;.log</code>