## [[XIA GENI Tutorial Oct 21, 2014]]

## Overview
<b>TODO:</b>

## Start and Test the Network
Once all of the network nodes are in the ready state we can boot the xia network.

<ol>
<li>Switch to the tutorial specific <code>.ssh/config</code> file.
 <ul>
  <li>Save your present config file
<pre>
mv ~/.ssh/config ~/.ssh/config.keep
</pre>
  <li>Create a tutorial specific config file and copy it to the .ssh directory.
<pre>
readyToLogin <slicename> --useSliceAggregates -o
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

<li>Examine the routing table
<pre>
bin/xroute
</pre>
The output should look like the following:
[[tutorial-routes.png |thumb|right|alt text| Routing table]]
The routing table output shows the routes for each of the 5 default principal types supported by XIA. In Part 2B of the tutorial we will add a new principal type and corresponding route table.

<li>Transfer files using the XIA CID principal type and use fallbacks in the DAG.
<ul>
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
<li><strong>TODO</strong> Discuss caching and DAG fallbacks here?<br>
Examine the route table on router1 to verify the content has been cached.<br>
<strong>TODO</strong>Insert image of updated route table.
<li>Transfer the file again and note how caching speeds up the process.
<pre>
get sample.txt sample.txt.2
</pre>
</ul>

<li>Discuss DAGs and visualize them in the <a href="http://www.cs.cmu.edu/~dnaylor/dagtool">DAGtool</a>?

</ol>

[[Tutorial Part 2B: Add the new principal type]]