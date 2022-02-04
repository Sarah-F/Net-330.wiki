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

