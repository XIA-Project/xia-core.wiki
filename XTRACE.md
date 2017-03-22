NAME
----

xtrace - manage packet tracing

DESCRIPTION
-----------

usage: xtrace \[-h\] \[--version\] \[-v | -V | -q\] \[iface\]

enable/disable XIA packet tracing

### positional arguments:

**iface**

ethernet interface to manage tracing on

### optional arguments:

**-h**, **--help**

show this help message and exit

**--version**

display version number

**-v**, **--verbose**

trace data packets

**-V**, **--noisy**

trace data and management packets (very noisy!)

**-q**, **--quiet**

disable packet traces

NOTE
----
if no parameters are given, status is printed for all XIA interfaces
