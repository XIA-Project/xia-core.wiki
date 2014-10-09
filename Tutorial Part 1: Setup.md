## [[XIA GENI Tutorial Oct 21, 2014]]

## Requirements
Please ensure the rolling are installed and configured correctly before the tutorial session.
* [Omni Tool](http://trac.gpolab.bbn.com/gcf/wiki/Omni) version 2.6 or later
* Make sure your ssl keys are correctly installed. The tutorial uses ssh port forwarding to log into and control the XIA nodes. See the [GENI  forwarding page](http://groups.geni.net/geni/wiki/HowTo/ForwardSSHAgent) for information on how this works.
* Windows users may wish to install [cygwin](http://cygwin.com) or the [Git Bash Shell](http://groups.geni.net/geni/wiki/HowTo/LoginToNodes#GitBashShell) so that they have a command prompt available. Alternately [Putty](http://www.putty.org) or similar graphical ssh client may be used.

## Setup Steps
**Note:** The command line steps on the following pages are not simple cut and paste commands. Required changes will be listed in the text. 
<ol>
<li>Create a slice<br>
Where <code>slicename</code> is <code>xiatutorial-&lt;your initials&gt;</code>. Remember to use the same slice name in the subsequent steps.
<pre>
omni createslice slicename
</pre>

<li>Create a sliver<br>
Where <code>agg-nickname</code> is one of the following aggregates that has the xia disk image pre-loaded.
 <ul>
 <li>utahddc-ig
 <li>nyc...
 <li><strong>TODO</strong> add more aggregates!
 </ul>
<pre>
omni createsliver -a agg-nickname slicename https://raw.githubusercontent.com/XIA-Project/xia-core/tutorial/tools/geni/tutorial.rspec
<pre>
<li>Check the status of your sliver<br>
Creating the XIA network will take approximately 15 minutes.
<pre>
readyToLogin slicename --useSliceAggregates
</pre>

Once all the nodes are up and running the output from readyToLogin should resemble the following:
<pre>
...

Router0's geni_status is: ready (am_status:ready)
User barrettd logs in to Router0 using:
	ssh -p 33851  -i /Users/dbarrett/.ssh/geni_key_portal barrettd@pc4.utahddc.geniracks.net
	ssh -p 33851  -i /Users/dbarrett/.ssh/id_rsa barrettd@pc4.utahddc.geniracks.net
	ssh -p 33851  -i /Users/dbarrett/.ssh/geni_cert_portal_key barrettd@pc4.utahddc.geniracks.net

Router1's geni_status is: ready (am_status:ready)
User barrettd logs in to Router1 using:
	ssh -p 33852  -i /Users/dbarrett/.ssh/geni_key_portal barrettd@pc4.utahddc.geniracks.net
	ssh -p 33852  -i /Users/dbarrett/.ssh/id_rsa barrettd@pc4.utahddc.geniracks.net
	ssh -p 33852  -i /Users/dbarrett/.ssh/geni_cert_portal_key barrettd@pc4.utahddc.geniracks.net

Server0's geni_status is: ready (am_status:ready)
User barrettd logs in to Server0 using:
	ssh -p 33853  -i /Users/dbarrett/.ssh/geni_key_portal barrettd@pc4.utahddc.geniracks.net
	ssh -p 33853  -i /Users/dbarrett/.ssh/id_rsa barrettd@pc4.utahddc.geniracks.net
	ssh -p 33853  -i /Users/dbarrett/.ssh/geni_cert_portal_key barrettd@pc4.utahddc.geniracks.net

Server1's geni_status is: ready (am_status:ready)
User barrettd logs in to Server1 using:
	ssh -p 33854  -i /Users/dbarrett/.ssh/geni_key_portal barrettd@pc4.utahddc.geniracks.net
	ssh -p 33854  -i /Users/dbarrett/.ssh/id_rsa barrettd@pc4.utahddc.geniracks.net
	ssh -p 33854  -i /Users/dbarrett/.ssh/geni_cert_portal_key barrettd@pc4.utahddc.geniracks.net

Host0's geni_status is: ready (am_status:ready)
User barrettd logs in to Host0 using:
	ssh -p 33850  -i /Users/dbarrett/.ssh/geni_key_portal barrettd@pc4.utahddc.geniracks.net
	ssh -p 33850  -i /Users/dbarrett/.ssh/id_rsa barrettd@pc4.utahddc.geniracks.net
	ssh -p 33850  -i /Users/dbarrett/.ssh/geni_cert_portal_key barrettd@pc4.utahddc.geniracks.net
</pre>
</ol>

Next [[Tutorial Part 2: XIA Introduction]]