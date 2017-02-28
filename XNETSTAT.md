NAME
----
xnetstat - manage socket table

DESCRIPTION
-----------
usage: xnetstat \[-h\] \[-f\] \[-p\] \[-t TYPE\] \[-s SORT\] \[-v\]

### optional arguments:
<dl>
<dt>-h, --help</dt>
<dd>show this help message and exit</dd>

<dt>-f, --flush</dt>
<dd>purge all STREAM sockets in TIME_WAIT state</dd>

<dt>-p, --purge</dt>
<dd>purge *ALL* STREAM sockets</dd>

<dt>-t TYPE, --type TYPE</dt>
<dd>only output information for the specified Socket type STREAM|DGRAM|RAW</dd>

<dt>-s SORT, --sort SORT</dt>
<dd>sort output on (p)ort, (t)ype, (s)tate, or (x)id</dd>

<dt>-v, --version</dt>
<dd>display version number</dd>
</dl>