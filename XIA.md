NAME
----

xia - manage an XIA node

DESCRIPTION
-----------

usage: xia [-h] [-v] [-q] {start,stop,status} ...

Control an XIA node

### positional arguments:

{start,stop,status}

add -h following command for additional arguments

<dl>
<dt>start</dt>
<dd>start an XIA node</dd>

<dt>stop</dt>
<dd>stop an XIA node</dd>

<dt>status</dt>
<dd>display node status</dd>

### optional arguments:

<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-v, --version</dt>
<dd>show program's version number and exit</dd>

<dt>-q, --quiet</dt>
<dd>hide status messages</dd>
</dl>

COMMANDS
--------

### START

usage: xia start \[-h\] \[-v\] \[-l LEVEL\] \[--click | --daemons\] \[--valgrind\] \[-s IP-ADDR\] \[-S\]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-v, --verbose</dt>
<dd>enable console logging (-vv to log daemons too)</dd>

<dt>-l LEVEL, --level LEVEL</dt>
<dd>set syslog level [0-7] (0=LOG_EMERG, 1=LOG_ALERT, 2=LOG_CRIT, 3=LOG_ERR, 4=LOG_WARNING, 5=LOG_NOTICE, 6=LOG_INFO, 7=LOG_DEBUG)</dd>

<dt>--click</dt>
<dd>only start click</dd>

<dt>--daemons</dt>
<dd>only start the XIA daemons</dd>

<dt>--valgrind</dt>
<dd>run click inside of valgrind</dd>

<dt>-s IP-ADDR, --sclient IP-ADDR</dt>
<dd>run the stats client and send output to IP-ADDR</dd>

<dt>-S, --sserver</dt>
<dd>run the XIA stats server on this node</dd>
</dl>

### STOP

usage: xia stop [-h] [-f]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-f, --force</dt>
<dd>act on all XIA processes</dd>
</dl>

### STATUS

usage: xia status [-h] [-f]

optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-f, --force</dt>
<dd>act on all XIA processes</dd>
</dl>
