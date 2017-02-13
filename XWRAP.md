NAME
----

xwrap - run application using the XIA interposition library [ ]()

DESCRIPTION
-----------

Run a standard socket application on an XIA network

xwrap \[-n &lt;name&gt;\] \[-tixwdv\] \[-o &lt;logfile&gt;\] cmd
\[args...\]

cmd is the application followed by any command line arguments it
requires [ ]()

### options:

**-n** &lt;name&gt; use host as the local hostname

**-t** log at entry of every wrapped API call

**-i** log informative messages

**-x** log XIA related messages

**-w** log warnings and errors

**-d** log send & recv buffers

**-v** log everything in the wrapper

**-o** &lt;logfile&gt; log to the specified file instead of stderr