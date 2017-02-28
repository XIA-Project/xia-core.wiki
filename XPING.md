NAME
----
xping - send XCMP ECHO\_REQUEST to network hosts

DESCRIPTION
-----------
xping \[-fqrv\] \[-c COUNT\] \[-i INTERVAL\] \[-l PRELOAD\] \[-s PKTSIZE\] host

### options:
<dl>
<dt>-c COUNT</dt>
<dd>stop after sending pings</dd>

<dt>-h, --help</dt>
<dd>display this help</dd>

<dt>-f</dt>
<dd>
flood ping. For every ECHO_REQUEST sent a period '.' is printed, while for ever ECHO_REPLY received a backspace is printed. This provides a rapid display of how many packets are being dropped.
</dd>

<dt>-i INTERVAL</dt>
<dd>wait interval seconds between packets</dd>

<dt>-l PRELOAD</dt>
<dd>fire off PRELOAD packets immediately wait interval seconds between pings</dd>

<dt>-q</dt>
<dd>quiet mode</dd>

<dt>-s PKTSIZE</dt>
<dd>send packets of size PKTSIZE bytes</dd>

<dt>-v</dt>
<dd>verbose output</dd>

<dt>-V --version</dt>
<dd>display the version number</dd>
</dl>