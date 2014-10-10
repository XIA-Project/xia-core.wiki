## [[XIA GENI Tutorial Oct 21, 2014]]

## Requirements
Please ensure the following are installed and configured correctly before the tutorial session.
* [Omni Tool](http://trac.gpolab.bbn.com/gcf/wiki/Omni) version 2.6 or later. Prior experience using omni will be helpful.
* Make sure your ssl keys are correctly installed. The tutorial uses ssh port forwarding to log into and control the XIA nodes. See the [GENI: forwarding page](http://groups.geni.net/geni/wiki/HowTo/ForwardSSHAgent) for information on how this works.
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
Where <code>agg-nickname</code> is one of the following aggregates that has the xia disk image pre-loaded. Building the network will take ~15 minutes. Using a different aggregate will require copying the ixia disk image over and will take longer to complete.
 <ul>
 <li>utahddc-ig
 <li>nyu-ig
 <li><strong>TODO</strong> add more aggregates!
 <li> <strong>TODO</strong> host the rspec somewhere outside the source tree.
 </ul>
<pre>
omni createsliver -a agg-nickname slicename https://raw.githubusercontent.com/XIA-Project/xia-core/tutorial/tools/geni/tutorial.rspec
<pre>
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
readyToLogin <slicename> --useSliceAggregates -o
mv ./sshconfig.txt ~/.ssh/config
</pre>
</ul>
</ol>

Next [[Tutorial Part 2: XIA Introduction]]