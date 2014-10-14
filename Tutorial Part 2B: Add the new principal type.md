## [[XIA GENI Tutorial Oct 21, 2014]]

## Add the new principal type: Load Balancing Server ID

Prerequisites: A running XIA network described in the previous part.

<ol>
<li>Bring up two replicas of a simple UDP based service.
<ul>
<li>Login to server0
<pre>
ssh -A server0
</pre>
<li>Start the simple GetTimeOfDay service
<pre>
nohup /xia-net/tutorial/lb_server &
</pre>
Now we can find service ID  <code>SID:0f00000000000000000000000000000123456789</code> is binded to <code>self</code> by executing
<pre>
/xia-net/bin/xroute
</pre>
<li>Login to host0 to see it working
<pre>
ssh -A host0
</pre>
then executing
<pre>
/xia-net/tutorial/lb_client
</pre>
will show you the server's response of datetime with its host name.
<li>Bring up another replica of that service on server1
<pre>
ssh -A server1
</pre>
<pre>
nohup /xia-net/tutorial/lb_server &
</pre>
Now you can see from host0 the service replica on server1 responds all the request because it overwrite the service ID record on the name server. 
</ul>
To this end, service ID is nothing but an identifier of the service. It works the same as a port number in TCP/IP network. Next, we will add more principle into SID.
<li>Add a new forwarding engine: the binary load balancer
<ul>
We already prepared skeleton codes of a new forwarding engine at <code>/xia-core/click/elements/xia/xianewxidroutetable.cc</code>. This source file is identical to the table based forwarding engine we've been using in XIA.
<li>Update the engine<br>
<ul>
<li>The goal of the new engine for SID is to balance the load between two service replicas. 
<li>As the forwarding table stores SID to port mapping. We randomly pick one port out of two when the engine looks up a SID from the table. 
<li>So, we open the file <code>xianewxidroutetable.cc</code> for editing. Go to line 582 in that source file
<pre>
/* GENI TUTORIAL: EDIT BEGIN
* route entry found
* start forwarding
*/
XIARouteData *xrd = (*it).second;
int port = xrd->port;
// check if outgoing packet
if(xrd->port != DESTINED_FOR_LOCALHOST && xrd->port != FALLBACK && xrd->nexthop != NULL) {
    p->set_nexthop_neighbor_xid_anno(*(xrd->nexthop));
}
return port;
/* GENI TUTORIAL: EDIT END
*/
</pre>
<li>We leverage the bits in variable <code>port</code>. We use its lowest 8 bits to store the port number of the service replica on server0 and the next lowest 8 bit for port number of server1.
<pre>
int port : 00000000      00000000      00000000     00000000
           unused 8 bits unused 8 bits portA 8 bits portB 8 bits
</pre>
<li>We assume the hybrid port variable is set by some routing protocol and here we just try to interpret it.
</ul>

</ul>
<li>Use this new engine for SID
<li>Compile and restart the network (just router1 or all of them??)
<li>Use this new engine: add route
<li>Test the load balancing SID
</ol>

[[Tutorial Part 3: Cleanup]]