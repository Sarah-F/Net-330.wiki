# Prerequisites
* on BTV Router, go to cli
* * Set default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP) 
```
enable
configure terminal
(config)# ip route 0.0.0.0 0.0.0.0 192.168.2.1
```
* * Use "default-information originate" in OSPF config to send default route to other routers in the area
```
enable
configure terminal
(config)# router ospf 1
(config-router)# default-information originate
```
* * Use "redistribute ospf 1" in BGP config to advertise all of the Foster 202 Co routes
```
enable
configure terminal
(config)# router bgp 1
(config-router)# redistribute ospf 1
```

# OSPF for routing within Foster 202 Co
* This was done in lab 9-1

# BGP routing for ISPs, Partner, Customer and external Foster 202
* on BTV Router, go to cli
* * Define router instance
```
router bgp AS_Number_for_Router
```