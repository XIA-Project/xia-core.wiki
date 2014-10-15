## [[XIA GENI Tutorial Oct 21, 2014]]

## Add the new principal type: Load Balancing ID (LID)

Prerequisites: A running XIA network described in the previous part.

In this part we will show you how to add a new principle type, Load Balancing ID (LID), and a new forwarding semantic associated with it.

The goal of LID is to balance requests between service replicas. In this tutorial, we will just implement load balancing between two replicas of a simple UDP-based service.

We will go through the following steps

* Start the service on both server0 and server1. Run the client on host0 to see the unicast output.
* Add a new forwarding semantic on the forwarding engine. It randomly selects next hop out of two candidates
* Add the new principal type: LID. Associate it with the new load balancing forwarding engine.
* Manually add a route of that type on router1 as we have no routing protocol for it yet.
* Run the client on host0. Contact the service via LID to see the load balancing behavior.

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
<li>Login to host0 to see it working
<pre>
ssh -A host0
</pre>
then executing
<pre>
/xia-net/tutorial/lb_client
</pre>
The server side will print the DAG (address) of the client:
<pre>
request from:
DAG 0 - 
AD:1000000000000000000000000000000000000000 1 - 
HID:0000000000000000000000000000000000000000 2 - 
SID:30000ff0000000000000000000000000c8c1f026
</pre>
The client side will print the response of date and time
<pre>
server0: Wed Oct 15 20:27:12 2014 GMT
</pre>
<li>Bring up another replica of that service on server1
<pre>
ssh -A server1
</pre>
<pre>
nohup /xia-net/tutorial/lb_server &
</pre>
Now you can see from host0 the service replica on server1 responds all the request because it overwrite the service ID record on the name server. <br>

The name, <code>lb.tutorial.xia<code>, recorded on the name server is
[[SID_DAG_conventional.png |thumb|right|alt text| SID DAG]]
</ul>
To this end, only on server is accessible if we use the fixed address with conventional principle types. Next, we will add the load balancing principle type to distributed load to both servers.

<li>Add a new forwarding engine: the binary load balancer
<ul>
We already prepared skeleton codes of a new forwarding engine for you. This source file is identical to the table based forwarding engine we've been using in XIA.
<li> Login to router1
<pre>
ssh -A router1
</pre>
All the updates should be done in router1.<br>
<li>Design
<ul>
<li>The goal of the new engine is to balance the load between two service replicas. 
<li>The forwarding engine looks up the next hop port number for a XID. The port number is stored in a integer but only the several lowest bits are use because there are number of physical ports are usually less than 100.
<pre>
int port : ?0000000           00000000    00000000     00000000
           ?=0 Physical ports zeros 8bits zeros 8bits  port number(0-255)
</pre>
<li>We could use the rest bits to store a second port number. We use the lowest 8 bits to store the port number of the service replica on server0 and the next lowest 8 bit for port number of server1.
<pre>
int port : 00000000  00000000         00000000     00000000
           unchanged indicator 8 bits portB 8 bits portA 8 bits
                     if portB is set
</pre>
We randomly pick one port out of two when the engine looks up a SID from the table. 
</ul>
<li>So, we open the file <code>/xia-core/click/elements/xia/xianewxidroutetable.cc</code>. for editing. Go to line 582 in that source file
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
int port : 00000000      00000000          00000000     00000000
           unused 8 bits indicator 8 bits  portB 8 bits portA 8 bits
                         if portB is set
</pre>
<li>We assume the hybrid port variable is set by some routing protocol and here we just try to interpret it.
<li>The basic logic goes like this
<pre>
IF port &gt;= (1&lt;&lt;16) THEN both portA and portB are used, randomly choose one from them
ELSE only portA is used, just select it
</pre>
<li>The C code of such logic is
<pre>
if(port &lt; (1&lt;&lt;16) && xrd->port != DESTINED_FOR_LOCALHOST && xrd->port != FALLBACK && xrd->nexthop != NULL) {
    p->set_nexthop_neighbor_xid_anno(*(xrd->nexthop));
}
else if (port >= (1&lt;&lt;16)){
    click_chatter("Load balancing");
    int random = rand();
    port = port & 0xFFFF; //clean high 16 bits
    if (random%2 == 0){   //random selection
        port = port & 0xFF; //use lowest 8 bits
    }
    else{
        port = port >> 8; //use lowest 9-16 bits
    }
    p->set_nexthop_neighbor_xid_anno(_bcast_xid); // next hop could be any host
    click_chatter("go to port %d", port);
}
</pre>
That is all for the forwarding engine of the new load balancing SID. Save that file.
</ul>
<li>Use this new engine for SID
<ul>Which XID uses which forwarding engine is defined in <code>/xia-core/etc/click/xia_router_lib.click</code>
<li>Open <code>xia_router_lib.click</code> to upgrade to the new engine. Starting at line 50:
<pre>
//GENI TUTORIAL: EDIT BEGIN
rt_AD, rt_HID, rt_SID, rt_CID, rt_IP :: XIAXIDRouteTable($local_addr, $num_ports);
//GENI TUTORIAL: EDIT END
</pre>
<li>Tell XIA to use <code>XIANEWXIDRouteTable</code> for SID. Change the code to 
<pre>
//GENI TUTORIAL: EDIT BEGIN
rt_AD, rt_HID, rt_CID, rt_IP :: XIAXIDRouteTable($local_addr, $num_ports);
rt_SID :: XIANEWXIDRouteTable($local_addr, $num_ports);
//GENI TUTORIAL: EDIT END
</pre>
Save it.
</ul>
<li>Compile and restart the network<br>
On router1
<pre>
cd /xia-core
make
bin/xiacontrol restart
</pre>
<li>Use this new engine: add route<br>
Now the new SID is deployed. We need to add routes telling router1 there are two service replicas.<br>
We know server0 connects to port <code>1</code> of router1 and server1 connects to port <code>2</code>. Then our hybrid port number should be 
<pre>
int port = 00000000 00000001  00000010  00000001 = 66049
           unused   two ports portB = 2 portA = 1
</pre>
Hence we could add a new route of the SID we use with a port number <code>66049</code>
<pre>
/xia-core/bin/xroute -a router1,SID,SID:0f00000000000000000000000000000123456789,66049
</pre>
Then we can see the route is added into router1
<pre>
/xia-core/bin/xroute
</pre>
<li>Test the load balancing SID<br>
Now we login to host0.
<pre>
ssh -A host0
</pre>
Then we run the lb_client multiple times
<pre>
/xia-core/tutorial/lb_client
</pre>
You should see that about 50% of the requests are served by server0, the other 50% are served by server1.
</ol>

[[Tutorial Part 3: Cleanup]]