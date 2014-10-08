## [[XIA Geni Tutorial Oct 21, 2014]]

## Cleanup Resources
Please release your resources once you have completed your experiment to make them available to other GENI experimenters.
<ol>
<li>From one of the nodes in your network, issue the XIA shutdown command.
<pre>
/xia-core/bin/xiacontrol stop
</pre>

<li>Logout from your test nodes.

<li>Delete the resources using omni.<br>
<code>AGC_NICKNAME</code> is the aggregate you chose in Part 1<br>
<code>slice name</code> is the name you chose for your test slice in Part 1
<pre>
omni deletesliver -a AGG_NICKNAME <slicename>
</pre>

<li>Restore your ssh configuration file
<pre>
mv ~/.ssh/config.keep ~/.ssh/config
</pre>
</ol>