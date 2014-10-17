## [[XIA GENI Tutorial Oct 21, 2014]]

## Requirements
Please ensure the following are installed and configured correctly before the tutorial session.
* [Omni Tool](http://trac.gpolab.bbn.com/gcf/wiki/Omni) version 2.6 or later. Omni should also be [configured](http://trac.gpolab.bbn.com/gcf/wiki/OmniConfigure/Automatic) prior to the tutorial. Prior experience using omni will be helpful.
* Make sure your ssl keys are correctly installed. The tutorial uses ssh port forwarding to log into and control the XIA nodes. See the [GENI: forwarding page](http://groups.geni.net/geni/wiki/HowTo/ForwardSSHAgent) for information on how this works.
* Windows users may wish to install [cygwin](http://cygwin.com) or the [Git Bash Shell](http://groups.geni.net/geni/wiki/HowTo/LoginToNodes#GitBashShell) so that they have a command prompt available. Alternately [Putty](http://www.putty.org) or similar graphical ssh client may be used.

## Setup Steps

Here we will be building a simple 5 node topology from an rspec file that we provide. The topology is as follows:<br>
[[XIA-tutorial-topo.jpg |thumb|right|alt text| XIA topology]]

**Note:** The command line steps on the following pages are not simple cut and paste commands. Required changes will be listed in the text. 
<ol>
<li>Create a slice<br>
Where <code>slicename</code> is <code>xiatutorial-&lt;your initials&gt;</code>. Remember to use the same slice name in the subsequent steps.
<pre>
omni createslice slicename
</pre>

<li>Create a sliver<br>
<code>agg-nickname</code> is the name of the rack you were provided with for use in the tutorials. Building the network will take ~15 minutes. 
<pre>
omni createsliver -a agg-nickname slicename https://raw.githubusercontent.com/XIA-Project/GENI/master/xiatutorial.rspec
<pre>

<li>Check the status of your sliver<br>
Creating the XIA network will take approximately 15 minutes.
<pre>
readyToLogin slicename --useSliceAggregates --no-keys
</pre>

If the network is building you should see some lines with "changing" like the one below:
<br>
[[XIA-changing.jpg |thumb|right|alt text| readyToLogin output]]

</ol>

Next [[Tutorial Part 2A: Running XIA over GENI]]