# Step I: Configure the Champlain College Router
1. Assign a General Prefix for the internal Champlain network.
* click on champlain router (CC-R)
* go to cli, 
```
enable
config t
(config)# ipv6 general-prefix champ-pre 2620:E4:C000::/64
```
* click on middlebury router (MC-R)
* go to cli, 
```
enable
config t
(config)# ipv6 general-prefix mid-pre 2001:1890:139D::/64
```

2. Configure FastEthernet 0/1 with an IP address using the named general prefix
* click on champlain router (CC-R)
* go to config, turn on fastEthernet0/1
* go to cli, 
```
enable
config t
(config)# interface fastethernet0/1 
(config-if)# ipv6 address 2620:E4:C000::1/64
```
* click on middlebury router (MC-R)
* go to config, turn on fastEthernet0/1
* go to cli, 
```
enable
config t
(config)# interface fastethernet0/1 
(config-if)# ipv6 address 2001:1890:139D::1/64
```
3. Enable IPv6 local routing
* click on champlain router (CC-R)
* go to cli, 
```
enable
config t
(config)# ipv6 unicast-routing 
```
* click on middlebury router (MC-R)
* go to cli, 
```
enable
config t
(config)# ipv6 unicast-routing 
```
# Step II: config Champlain Host using SLAAC
* SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address
* On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configration
* You should see the IP address populate starting with 2620:e4:c000......
* From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed
* click on Champlain host pc
```
* Go to champlain host, open desktop, open ip configuration, click automatic on the ipv6 address section
*Close ip configuration, in desktop click command prompt, ping 2620:e4:c000::1
```
* click on middlebury host pc
```
* Go to middlebury host, open desktop, open ip configuration, click automatic on the ipv6 address section
*Close ip configuration, in desktop click command prompt, ping 2001:1890:139D::1
```

# Step III: Repeat Steps I and II for Middlebury
* Step 3 was to repeat steps for middlebury but we did everything at the same time

# Step IV: Configure VTEL Router
* Enable ipv6 unicast-routing as you did with Champlain and Middlebury
```
* click on VTEL router
* go to cli, 
enable
config t
(config)# ipv6 unicast-routing 
```
* Assign an IP address to F0/0 using the "eui" shortcut.  This essentially sets the prefix and then uses that MAC address for the host portion.  This is similar to auto-config but is used on the router itself
* e.g. On interface FastEthernet 0/0: ipv6 address x.x.x.x::/64 eui-64  where x's are the VTEL prefix
```
* click on VTEL router
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 address 1800:2200:185::/64 eui-64
```
* Make sure interface is not shutdown
```
* go to config, turn on fastEthernet0/0
```
* Exit config mode and run "show ipv6 interface brief" to see that an IPv6 address is assigned
```
* click on VTEL router
* go to cli, 
* exit out of config mode
VTEL-R# show ipv6 interface brief
```

# Step V: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses
* On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure: ipv6 address autoconfig
* Make sure interfaces are not shutdown
```
* click on champlain router (CC-R)
* go to config, turn on fastEthernet0/0
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 address autoconfig
```
```
* click on middlebury router (MC-R)
* go to config, turn on fastEthernet0/0
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 address autoconfig
```
* Use show ipv6 interface brief to make sure they have addresses on the VTEL network
```
* click on champlain router (CC-R)
* go to cli, 
* exit out of config mode
CC-R# show ipv6 interface brief
```
```
* click on middlebury router (MC-R)
* go to cli, 
* exit out of config mode
MC-R# show ipv6 interface brief
```
* Ping among the router VTEL addresses to ensure connectivity

# Step VI: Configure IPv6 RIP so that the Routes are Broadcast
* On all 3 routers - and each interface using IPv6 - enable RIP with a process number.
* *  From interface config mode "ipv6 rip processx enable" in which x can be any number but "1" is common.
* Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers (Deliverable 1)
* You should now be able to ping Champlain Host to Middlebury Host! (Deliverable 2)
```
* click on Champlain Router
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 rip process1 enable
(config)# interface fastethernet0/1 
(config-if)# ipv6 rip process1 enable
*****
* click on Middlebury router
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 rip process1 enable
(config)# interface fastethernet0/1 
(config-if)# ipv6 rip process1 enable
*****
* click on VTEL router
* go to cli, 
enable
config t
(config)# interface fastethernet0/0 
(config-if)# ipv6 rip process1 enable
```


Submit:

Screenshots of output from "show ipv6 route" command on all 3 routers
```
* click on champlain router (CC-R)
* go to cli, 
* exit out of config mode
CC-R# show ipv6 route
*****
* click on Middlebury router (MC-R)
* go to cli, 
* exit out of config mode
CC-R# show ipv6 route 
*****
* click on VTEL router
* go to cli, 
* exit out of config mode
CC-R# show ipv6 route
```
Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts
```
* click on Champlain host pc
* click command prompt
* ping 2001:1890:139D::1
*****
* click on middlebury host pc
* click command prompt
* ping 2620:e4:c000::1
```