II. Build
1. Configure Hospital Router
* Enable Routing
```
#config t (config)
#ip routing (turns on routing on multilayer switches) (config)#interface vlan 1 (and 100,200,300,400)
(config-if)#ip address 10.x.y.1 255.255.255.0 (set the ip address of 10.11.0.1 for vlan 100 on a routing switch) 
(config-if)#no shutdown
```
3.COnfigure North WIng Edge Switch 
(config)interface range FastEthernet 0/x-y (x is the first port and y is the last port) (automatically enters you into "config-if-range" mode)
(config-if-range)switchport access vlan x (x is the VLAN number)
