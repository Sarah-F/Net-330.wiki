Lab 2-1 Subnet Design

Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
* enable = enters enable mode 
* config t or configure terminal = enters configure mode (config)
* exit = exits current mode
* show run = shows running configuration
* write = saves changes to startup configuration

Commands to create VLANS on edge switches
* Open the config tab on the switch
* Enter the VLAN number
* Enter the VLAN name
* Click Add

Setting access and trunk ports on switch
* (config)interface range FastEthernet 0/x-y (x is the first port and y is the last port)
(automatically enters you into "config-if-range" mode)
* (config-if-range)switchport access vlan x (x is the VLAN number)

Configure interfaces in "ranges"
* On the east core and west core switch, and east edge 01 and east edge 02, on fast ethernet01 and fast ethernet 02 click the drop-down menu that currently says "access" and switch that to "trunk"
Assign the appropriate VLANs


Enable Routing
The Core Switches are multi-layer and can route
We will use the EAST-Core Switch as the Router
Enable routing on the the East-Core Switch
Assign the router addresses from the table in step 1 to:
VLANs 100,110,130, 140 to East-Core
Useful Commands:

```
#config t
(config)#ip routing (turns on routing on multilayer switches)
(config)#interface vlan 100 (brings you into vlan interface config mode)
(config-if)#ip address 10.x.y.1 255.255.255.0 (set the ip address as the gateway 10.x.y.1 for vlan 100 on a routing switch)
(config-if)#no shutdown
```