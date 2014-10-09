## [[XIA GENI Tutorial Oct 21, 2014]]

## Start and Test the Network
Once all of the network nodes are in the ready state we can boot the xia network.

<ol>
<li>Log into Router1<br>
The <code>.ssh/config</code> file is case sensitive so lower case host names won't work here.
<pre>
ssh -A Router1
</pre>

<li>Boot the network<br>
The <code>xiacontrol</code> script logs into each of the nodes in the network and starts the XIA stack.<br>
Valid <code>xiacontrol</code> arguments are:
<ul>
<li><code>start</code>
<li><code>restart</code>
<li><code>stop</code>
<li><code>check</code>
</ul>
<pre>
cd /xia-core
bin/xiacontrol start
</pre>

<li>Examine the routing table
<pre>
bin/xroute
</pre>
The output should look like the following:
[[tutorial-routes.png |thumb|right|alt text| Routing table]]
The routing table output shows the routes for each of the 5 default principal types supported by XIA. In Part 4 of the tutorial we will add a new principal type and corresponding route table.

<li>run some applications <strong>TODO</strong> what do we want to show?

<li>Discuss DAGs and visualize them in the <a href="http://www.cs.cmu.edu/~dnaylor/dagtool">DAGtool</a>?

</ol>

[[Tutorial Part 3: Add the new principal type]]