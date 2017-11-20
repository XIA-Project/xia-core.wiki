NAME
----

addtopeer - join a neighbor AD

DESCRIPTION
-----------

usage: addtopeer \[-h\] \[-v\] \[-u USER\] \[-p PORT\] \[-d DEST\] \[-l\] \[host \[host ...\]\]

Update trusted.conf on neighboring ADs with our controller's DAG. Also copies `resolv.conf` if it exists

### positional arguments:

host

zero or more addresses

### optional arguments:

<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-v, --version</dt>
<dd>show program's version number and exit</dd>

<dt>-u USER, --user USER</dt>
<dd>remote host username</dd>

<dt>-p PORT, --port PORT</dt>
<dd>ssh server port</dd>

<dt>-d DEST, --dest DEST</dt>
<dd>path to the destination directory</dd>

<dt>-l, --localonly</dt>
<dd>update local trusted.conf file instead of remote</dd>
</dl>

