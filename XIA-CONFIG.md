NAME
----

xia-config - configure an XIA node

DESCRIPTION
-----------

usage: xia-config [-h] [-v] [-q] {info,clean,host,router,controller} ...

configure an XIA node

### positional arguments:

{info,clean,host,router,controller}

add -h following arguments for additional options

<dl>
<dt>info</dt>
<dd>display current configuration</dd>

<dt>clean</dt>
<dd>delete configuration and generated files</dd>

<dt>host</dt>
<dd>configure as an XIA host</dd>

<dt>router</dt>
<dd>configure as an XIA router</dd>

<dt>controller</dt>
<dd>configure as an XIA controller</dd>
</dl>

### optional arguments:

<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-v, --version</dt>
<dd>show program's version number and exit</dd>

<dt>-q, --quiet</dt>
<dd>hide status messages</dd>
</dl>

COMMANDS
--------

### INFO

usage: xia-config info [-h]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>
</dl>

### CLEAN

usage: xia-config clean [-h]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>
</dl>

### HOST

usage: xia-config host [-h] [-i iface [iface ...]] [-p {4,8}] [-w MAC,IP:PORT]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-i iface [iface ...], --ignore iface [iface ...]</dt>
<dd>ignore interface</dd>

<dt>-p {4,8}, --ports {4,8}</dt>
<dd># of interfaces (default=4)</dd>

<dt>-w MAC,IP:PORT, --waveserver MAC,IP:PORT</dt>
<dd>connect via a waveserver</dd>
</dl>

### ROUTER

usage: xia-config router [-h] [-i iface [iface ...]] [-p {4,8}] [-w MAC,IP:PORT]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-i iface [iface ...], --ignore iface [iface ...]</dt>
<dd>ignore interface</dd>

<dt>-p {4,8}, --ports {4,8}</dt>
<dd># of interfaces (default=4)</dd>

<dt>-w MAC,IP:PORT, --waveserver MAC,IP:PORT</dt>
<dd>connect via a waveserver</dd>
</dl>

### CONTROLLER

usage: xia-config controller [-h] [-i iface [iface ...]] [-p {4,8}] [-w MAC,IP:PORT] [-n] [-r]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-i iface [iface ...], --ignore iface [iface ...]</dt>
<dd>ignore interface</dd>

<dt>-p {4,8}, --ports {4,8}</dt>
<dd># of interfaces (default=4)</dd>

<dt>-w MAC,IP:PORT, --waveserver MAC,IP:PORT</dt>
<dd>connect via a waveserver</dd>

<dt>-n, --nameserver</dt>
<dd>run the nameserver on this node</dd>

<dt>-r, --rendezvous</dt>
<dd>run a rendezvous server on this node</dd>
</dl>
