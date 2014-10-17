## [[XIA GENI Tutorial Oct 21, 2014]]

## Overview
In this part of the tutorial we will walk you through setting up a simple 5 node topology and then running a simple file transfer across the network. We show how XIA enables opportunistic file caching using Content Identifiers (CIDs) by fetching the same content from (now populated) content caches within the network. We'll see how these transfers work in detail by examining packets on the wire.

## Start and Test the Network
Once all of the network nodes are in the ready state we can boot the xia network.

Here's our 5 node topology once again:
**TODO** Topo screenshot

<ol>
<li>Check the status of your sliver<br>
Creating the XIA network will take approximately 15 minutes.
<pre>
readyToLogin slicename --useSliceAggregates --no-keys
</pre>

Once all the nodes are up and running the output from readyToLogin should resemble the following:
[[GENI-Ready.png |thumb|right|alt text| readyToLogin output]]

<li>Switch to the tutorial specific <code>.ssh/config</code> file.
 <ul>
  <li>Save your present config file
<pre>
mv ~/.ssh/config ~/.ssh/config.keep
</pre>
  <li>Create a tutorial specific config file and copy it to the .ssh directory.
<pre>
readyToLogin <slicename> --useSliceAggregates -o slicename
mv ./sshconfig.txt ~/.ssh/config
</pre>
</ul>
<li>Log into router1<br>
<pre>
ssh -A router1
</pre>

<li>Boot the network<br>
<pre>
cd /xia-core
tutorial/xboot
</pre>
Once you see many lines that say "running" at the end, hit enter.

<li>Examine the routing table on <code>router1</code>
<pre>
bin/xroute
</pre>
The output should look like the following:
**TODO** Update screen
[[tutorial-routes.png |thumb|right|alt text| Routing table]]
The routing table output shows the routes for each of the 5 default principal types supported by XIA. Notice specific routes for each device connected directly to <code>router1</code>, as well as some control router (e.g., routes with negative port values) and default routes. In Part 2B of the tutorial we will add a new principal type to this forwarding table.<br>
<br>
Run the following command to see the routing table without using human-readable names
<pre>
bin/xroute -v
</pre>
It will look like:
**TODO** screenshot

<li>Transfer files using the XIA CID principal type and use fallbacks in the DAG.
<ul>
<li>Run tcpdump on <code>router1</code>.
<pre>
sudo tcpdump -i eth1 "not ether dst ff:ff:ff:ff:ff:ff"
</pre>
<li>Open a new terminal window, log into <code>server0</code> and start the <code>xftp_basic_server</code>.
<pre>
ssh server0
cd /xia-core/applications/example
./xftp_basic_server
</pre>
 <li>Open a new terminal window, log into <code>host0</code> and start the <code>ftp_basic_client</code>.
<pre>
ssh host0
cd /xia-core/applications/example
./xftp_basic_client
</pre>
Transfer a file.<br>
<strong>NOTE:</strong> The first time the file is transferred, it will be cached at intervening routers and on the destination host in case it will be requested again.
<pre>
get sample.txt sample.txt.1
</pre>
<li>Note how CID requests have gone through <code>router1</code> to reach <code>server0</code> (by means of the output of tcpdump) **TODO** tcpdump image
</ul>


<li>See the effects of opportunistic caching.
<ul>
<li>Note how the network (e.g., <code>router1</code>) has opportunistically cached this content.
<pre>
C-c
bin/xroute
</pre>
**TODO** screenshot
<li>Relaunch tcpdump on <code>router1</code>
<pre>
sudo tcpdump -i eth1 "not ether dst ff:ff:ff:ff:ff:ff"
</pre
<li>Transfer the file again (requesting from <code>host0</code>) and note how caching speeds up the process.
<pre>
get sample.txt sample.txt.2
</pre>
<li>Note how CID requests have <b>not</b> gone through <code>router1</code> to reach <code>server0</code> (by means of the output of tcpdump) **TODO** screenshot
</ul>
</ol>

[[Tutorial Part 2B: Add the new principal type]]