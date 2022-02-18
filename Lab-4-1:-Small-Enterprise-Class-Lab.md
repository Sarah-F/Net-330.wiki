II. Build
1. Configure Hospital Router
* Enable Routing
```
#config t (config)
#ip routing (turns on routing on multilayer switches) 
(config)#interface vlan 1 (and 100,200,300,400)
(config-if)#ip address 10.x.y.1 255.255.255.0 (set the ip address of 10.11.0.1 for vlan 100 on a routing switch) 
(config-if)#no shutdown
```
3.Configure North Wing Edge Switch 
```
(config)interface range FastEthernet 0/x-y (x is the first port and y is the last port) (automatically enters you into "config-if-range" mode)
(config-if-range)switchport access vlan x (x is the VLAN number)

go to cli
(config)interface range FastEthernet 0/4-9
(config-if-range)switchport access vlan 100
exit
(config)interface range FastEthernet 0/10-13
(config-if-range)switchport access vlan 200
exit
(config)interface range FastEthernet 0/14-19
(config-if-range)switchport access vlan 300
```

5. Configure DHCP Server
* How to create pools
* * go to the server you created and labeled DHCP-01
* * Go to the Services tab and select DHCP
* * Enable DHCP by clicked the on button next to the service section
* * Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs
* Working with serverPool
* * Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
* * Leave DNS at 0.0.0.0
* * Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* * Subnet Mask for that VLAN- get this correct!
* * Maximum Users - set this close to the requirements in your Subnet Table
* * TFTP leave at 0.0.0.0
* * Assigning ip helper addresses

* To get DHCP working - don't forget "Helper"
* on the hospital router
* Go to the DHCP cli
```
#enable
#config t
#interface vlan 100
#ip helper-address 10.11.6.10
* Repeat steps for each user vlan
```

7. Configure DNS
* Create A Records for your two servers:
* On the DNS server, go to services and select DNS
* * Turn on DNS
* * Create A records
* * Name: ns.station-number-word.com Address: 10.11.6.20
* * Name: dhcp.station-number-word.com Address: 10.11.6.21
