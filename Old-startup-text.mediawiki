==Multi-Node Topologies==
You can also run an XIA network on multiple directly connected physical nodes by running an instance of Click on each one with a configuration file containing a single host or router. Our <tt>xianet</tt> script can start Click with the appropriate configuration file and launch the correct network service daemons for you.

===Starting a Host===
The <tt>-t</tt> flag instructs <tt>xianet</tt> to launch Click with a configuration file for a single host. Since this XIA host will be communicating with other hosts/routers over a physical network, you need to tell Click which of your machine's network interfaces it should use as the XIA host's interface (the prototype currently only supports one interface per host). By default, <tt>xianet</tt> uses the first interface listed in <tt>ifconfig</tt>. Use the <tt>-I</tt> flag to specify a different one. For example:
<pre>
cd /xia-core
bin/xianet -t -I eth2 start
</pre>

If you want to run the name server on this host, add the <tt>-n</tt> flag. '''Important:''' You must also pass <tt>-n</tt> to <tt>xianet</tt> on the host's first-hop router. Also, don't forget to make sure that the nameserver DAG in <tt>xia-core/etc/resolv.conf</tt> on each node in the network points to this host.

===Starting a Router===
The <tt>-r</tt> flag instructs <tt>xianet</tt> to launch Click with a configuration file for a single router. Since this XIA router will be communicating with other hosts/routers over a physical network, you need to tell Click which of your machine's network interfaces it should use as the XIA router's interfaces (the prototype currently supports up to four interfaces per router). By default, <tt>xianet</tt> uses the first four interfaces listed in <tt>ifconfig</tt>. You can tell <tt>xianet</tt> to '''ignore''' certain interfaces with the <tt>-f</tt> flag. For example:
<pre>
cd /xia-core
bin/xianet -r -f wlan0,eth1 start
</pre>

If the name server is connected to this router, don't forget to use the <tt>-n</tt> flag as well.
