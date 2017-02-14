==Setup==

==Online Documentation==
This WIKI is the main source of documentation for using XIA.

XIA related papers are available on the [http://cs.cmu.edu/~xia/ XIA home page].

Technical documentation for the XIA [http://cs.cmu.edu/~xia/api/ APIs] is also on the internet, but more up to date API documents can be generated locally on XIA nodes. See the [[Set Up An XIA Environment#Generate_API_Documentation | Generate Documentation]] section for instructions. 

==Plan Your Network==

'''NOTE:''' The current XIA routing code does not support multiple routers per AD. We expect to have a new SDN based routing implementation in the near future that removes this limitation.



'''TODO:''' Add some drawings here.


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


==Connecting Disjoint XIA Nodes/Networks through IP==
'''TODO:''' Finish

XIA nodes can tunnel traffic through IP using the 4ID principal type when there is no end-to-end XIA connectivity. This is accomplished by using the Dual Stack (XIA & IP) Click configuration files.

'''DUAL STACK HOST:'''
<pre>
xianet -4t -I <IP interface> start
</pre>
(If behind a NAT, add  <pre>-m <external IP></pre>  and make sure port forwarding is set up on UDP port 1001)

'''DUAL STACK ROUTER:'''
<pre>
xianet -4r -I <IP interface> start
</pre>
If behind a NAT, use the <code>-m</code> flag as above.

'''OTHER PURE XIA ROUTERS IN CLOUD:'''
<pre>
xianet -r -m <IP of cloud's dual stack router> start
</pre>

'''ON EACH NODE:'''
Make sure the nameserver DAG in <code>etc/resolv.conf</code> has the IP address of the node/cloud running the nameserver.



You can of course still add the normal flags to any of these, such as -n for nameserver and -f to ignore certain interfaces. If you just run this between two hosts (the server and your laptop), you should only need to run the dual stack host command on each node.


===Resources===
* [[System Utilities]]
* [[Wireshark]]


<br /><br />
{|
|[[Set Up An XIA Environment|Previous: Set Up An XIA Environment]]
|[[Sample Applications|Next: Sample Applications]]
|}