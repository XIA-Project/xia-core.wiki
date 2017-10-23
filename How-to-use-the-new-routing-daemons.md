The [https://github.com/XIA-Project/xia-core/tree/v2-routing v2-routing branch] contains new SDN style routing daemons for use with XIA. This code improves on the older routing code by adding support for multiple routers per AD as well as additional logic that only lets trusted routers join an AD and will only connect to trusted peer ADs.


== New Features ==
* ADs can contain multiple routers
* each AD has a SDN controller that generates routes for all of the routers in the domain, and talks to the SDN in other ADs. The controller can also act as a router, so you don’t have to add a new node for it.
* controllers will only talk to controllers in neighbor domains that they trust. Unknown networks can’t join
* but controllers will trust ADs that are trusted by ADs that they trust. So this means you only have to trust your direct neighbors, and will automatically trust any ADs that they trust
*  there is a new daemon called xhostd that runs on each host node. It simply sends keep alive messages to the router it is connected to
* routers have a lot less overhead, and messages are sent out less often which seems to help with network performance.

controllers have a file named trusted.conf that lists the DAGs for controllers in the neighboring domains that it wants to talk to. Controllers only need to trust directly connected ADs. They will automatically trust the chain of ADs trusted by the neighbor.

routers use a file named RHID.cred to know which AD to join. It contains a hash of the AD and is used to validate the controller. This prevents edge routers from joining neighboring ADs. It also prevents untrusted routers from being added to the network.

== Configuring The Network ==

=== Example Network === 
Here’s how to set up a mixed network (2 ADs, AD1 has an additional router) :
AD0-host0 <-> AD0-controller0  <—> AD1-router1 <-> AD1-Controller1 <-> AD1-Host1

You only need to do the setup steps when you first run the network or when you add new routers or ADs to the network
The nameserver can go anywhere, but I run it on one of the controllers to make setup a little easier.

=== Short Version ===
* start the controller in each AD
* generate config files
* stop the controller
* copy RHID.cred to the etc directory on all routers in the AD
* append etc/controller.conf to the etc/trusted.conf file on the controller in directly connected neighbor ADs
* copy etc/resolv.conf to all controllers
* start the network (controllers use the same switches as routers but also need -S)

=== Long Version ===

AD1-Controller
* start the controller to generate config files
  xianet -rSn start (plus any other of the normal switches. S indicates that the node runs as a controller)

* create a network credential and copy it to the routers in the AD
  python daemons/xnetjd/credmgr.py -r
  scp RHID.cred router1:xia-core/etc

* stop the controller
  xianet stop

* copy/append the the AD1 controller definition to the controller in AD0
scp xia-core/etc/controller.conf controller0:xia-core/etc/trusted.conf

* copy etc/resolv.conf to the other controller. It only needs to be copied to other controllers, it doesn’t need to be copied to routers anymore.
scp etc/resolv.conf controller0:xia-core/etc

AD0-Controller
* start the controller to generate controller.conf
  xianet -rS start
  xianet stop

* Copy the controller.conf file to AD1
  scp controller.conf controller1:xia-core/etc/trusted.conf


You can start the network normally now
   Controller0: xianet -rS start
   Controller1: xianet -rSn start
   routers: xianet -r start
   hosts: xianet -t start