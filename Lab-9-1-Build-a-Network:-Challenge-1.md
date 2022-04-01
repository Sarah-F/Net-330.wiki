1. Configuring Interfaces
* Configured connected interfaces, put correct IP's on all routers
* BTV-DIST-MultiLayer Switch - VLANS
> * ON BTV-DIST-MultiLayer Switch, to enable routing
> > * Open cli
```
enable
configure terminal
(config)#ip routing
(config)#interface vlan 5
(config-if)#ip address 172.16.5.1 255.255.255.0
(config-if)#no shutdown
(config)#interface vlan 6
(config-if)#ip address 172.16.6.1 255.255.255.0
(config-if)#no shutdown
(config)#interface vlan 10
(config-if)#ip address 172.16.10.2 255.255.255.0
(config-if)#no shutdown
```
* ON BTV-Dist Multi-LayerSwitch, assign ports to correct vlans, go to Config, Interfaces
> * FastEthernet0/1: VLAN 10
> * FastEthernet0/2: VLAN 5
> * FastEthernet0/2: VLAN 6

Test ping: On User-Laptop (172.16.5.2), ping DataCenter-Station (172.16.6.2)
At this moment i cannot ping the BTV-Router or the montreal pc

2. Configuring Routing - OSPF

Go to BTV-Router, Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 192.168.2.1 0.0.0.3 area 0
#(config-router) network 172.16.0.2 0.0.0.3 area 0
#(config-router) network 172.16.10.1 0.0.0.255 area 0
```

Go to MTL-Router Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 172.16.0.1 0.0.0.3 area 0
#(config-router) network 172.16.20.1 0.0.0.255 area 0
```

Go to BTV-Dist-Multi-LayerSwitch, Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 172.16.5.1 0.0.0.255 area 0
#(config-router) network 172.16.6.1 0.0.0.255 area 0
#(config-router) network 172.16.10.1 0.0.0.255 area 0
```

On BTV-Router, on cli
```show ip route```

On MTL-Router, on cli
```show ip route```

On User-Laptop, ping Montreal Laptop
```ping 172.16.20.2```