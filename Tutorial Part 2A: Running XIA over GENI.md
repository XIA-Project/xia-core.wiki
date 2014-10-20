## [[XIA GENI Tutorial Oct 21, 2014]]

## Overview
In this part of the tutorial we will walk you through setting up a simple 5 node topology and then running a simple file transfer across the network. We show how XIA enables opportunistic file caching using Content Identifiers (CIDs) by fetching the same content from (now populated) content caches within the network. We'll see how these transfers work in detail by examining packets on the wire.

## Start and Test the Network
Once all of the network nodes are in the ready state we can boot the xia network.

Here's our 5 node topology once again:
[[XIA-tutorial-topo.jpg |thumb|right|alt text| XIA Topology]]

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
<li>Add private key (associated with your public key on the GENI portal) to ssh-agent so ssh can forward your credentials.
<pre>
ssh-add /path/to/private_key
</pre>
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

[[XIA-router1-fib.jpg |thumb|right|alt text| Routing table]]
The routing table output shows the routes for each of the 5 default principal types supported by XIA. Notice specific routes for each device connected directly to <code>router1</code>, as well as some control router (e.g., routes with negative port values) and default routes. In Part 2B of the tutorial we will add a new principal type to this forwarding table.<br>
<br>
Run the following command to see the routing table without using human-readable names
<pre>
bin/xroute -v
</pre>
It will look like:
[[XIA-router1-fib-v.jpg |thumb|right|alt text| Routing table -v]]

<li>We're going to transfer a file from <code>server0</code> to <code>host0</code> using an ftp-like protocol. To do this over XIA, we first send a request to an service (SID) residing on <code>sever0</code> that returns us a list of content (CIDs) to fetch. We then request these CIDs from the network (providing a fallback to the HID for <code>server0</code>). Since the network does not know about these CIDs, the fallback to <code>server0</code> is used and the content is returned from <code>server0</code>. Thus all content is transferred from <code>server0</code>. We will verify this by using tcpdump on the link between <code>router1</code> and <code>server0</code>.

<ul>
<li>Run tcpdump on <code>router1</code>.
<pre>
sudo tcpdump -i `ifconfig | awk '/10.10.3.1/ {print $1}' RS="\n\n"` "not ether dst ff:ff:ff:ff:ff:ff"
</pre>
This monitors all traffic between <code>router1</code> and <code>server0</code>, ignoring broadcast traffic.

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
<li>Transfer a file.<br>
<pre>
get sample.txt sample.txt.1
</pre>
<li>Close tcpdump on <code>router1</code>
<pre>
C-c
</pre> 
[[XIA-router1-tcpdump-nocache.jpg |thumb|right|alt text| tcpdump image]]
Note how CID requests have gone through <code>router1</code> to reach <code>server0</code> by looking at the number of packets transmitted.
</ul>


<li>See the effects of opportunistic caching.<br>
When the content (CIDs) were being transferred through the network, routers opportunistically cached them. Now when future requests for these CIDs are sent, the fallback to <code>server0</code> does not need to be used, and the requests can be satisfied by the network itself. This means that there should be much less traffic on the link between <code>router1</code> and <code>server0</code>, verified using tcpdump.

<ul>
<li>First, verify that the network (e.g., <code>router1</code>) has opportunistically cached this content.
<pre>
bin/xroute
</pre>
[[XIA-router1-fib-cache.jpg |thumb|right|alt text| router cached]]
Note the many CIDs with "self" routes indicating the content is cached in <code>router1</code>

<li>Relaunch tcpdump on <code>router1</code>
<pre>
sudo tcpdump -i `ifconfig | awk '/10.10.3.1/ {print $1}' RS="\n\n"` "not ether dst ff:ff:ff:ff:ff:ff"
</pre>

<li>Transfer the file again on <code>host0</code>.
<pre>
get sample.txt sample.txt.2
</pre>

<li>Close tcpdump on <code>router1</code>
<pre>
C-c
</pre> 
[[XIA-router1-tcpdump-cache.jpg |thumb|right|alt text| tcpdump image]]
Note how CID requests have <b>not</b> gone through <code>router1</code> to reach <code>server0</code> by looking at the number of packets transmitted.

<li>Close xftp on <code>server0</code>
<pre>
C-c
</pre>

<li>Close xftp on <code>host0</code>
<pre>
C-c
</pre>
</ul>
</ol>

[[Tutorial Part 2B: Add the new principal type]]