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
<li>Use this new engine for SID
<li>Compile and restart the network (just router1 or all of them??)
<li>Use this new engine: add route
<li>Test the load balancing SID
</ol>

[[Tutorial Part 3: Cleanup]]