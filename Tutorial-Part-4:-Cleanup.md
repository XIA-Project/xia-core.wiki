## [[XIA Geni Tutorial Oct 21, 2014]]

## Cleanup Resources
Please release your resources once you have completed your experiment to make them available to other GENI experimenters.

1 From one of the nodes in your network, issue the XIA shutdown command.
``` 
/xia-core/bin/xiacontrol stop
```
2 Logout from your test nodes.

3 Delete the resources using omni.<br>
<code>AGC_NICKNAME</code> is the aggregate you chose in Part 1<br>
<code>slice name</code> is the name you chose for your test slice in Part 1
```
omni deletesliver -a AGG_NICKNAME <slicename>
```
4 Restore your ssh configuration file
```
mv ~/.ssh/config.keep ~/.ssh/config
```