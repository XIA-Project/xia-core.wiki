NAME
----

xarp - manage XIA ARP table [ ]()

DESCRIPTION
-----------

usage: xarp \[-h\] \[-v\] \[-p\] \[-c\] \[-a iface hid mac static\] \[-d
iface hid\] [ ]()

### optional arguments:
<dl>
<dt>-h, --help</dt>

<dd>show this help message and exit</dd>

<dt>-v, --version</dt>

<dd>display version number</dd>

<dt>-p, --print</dt>

<dd>print the ARP table (default action)</dd>

<dt>-c, --clear</dt>

<dd>purge all entries in the ARP tables</dd>

<dt>-a iface hid mac static, --add iface hid mac static</dt>

<dd>Add an ARP table entry</dd>

<dt>-d iface hid, --delete iface hid</dt>

<dd>Delete an ARP table entry</dd>
</dl>

Note: add, clear, and delete are mutually exclusive