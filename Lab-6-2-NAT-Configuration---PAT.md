# Lab 6-2 NAT Configuration - PAT

## Configure interfaces
* on Router 1, 
* in cli:
```
Router>enable
Router#configure terminal
Router(config)#hostname R1
R1(config)#interface fastethernet 0/0
R1(config-if)#ip address 192.168.0.1 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip address 30.0.0.1 255.0.0.0
R1(config-if)#no shutdown
R1(config-if)#exit
```

* on Router 2, 
* in cli:
```
Router>enable
Router#configure terminal
Router(config)#hostname R2
R2(config)#interface fastethernet 0/0
R2(config-if)#ip address 20.0.0.1 255.0.0.0
R2(config-if)#no shutdown
R2(config-if)#exit
R2(config)#interface serial 0/0/0
R2(config-if)#ip address 30.0.0.1 255.0.0.0
R2(config-if)#no shutdown
R2(config-if)#exit
```

## Configure Routing
* on Router 1, 
* in cli:
```
R1(config)#ip route 0.0.0.0 0.0.0.0 30.0.0.2
```
* At this point, there should be no connectivity between the PC's and the external networks/server. Ping will fail to 20.0.0.2

## Configure PAT on Router 1
* 1. Define "Inside" and "Outside" interfaces
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
* 2. Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
* 3. Create an access-list that defines which internal IP's can use the Public IP pool test
```
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```
* 4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.
```
R1(config)#ip nat inside source list 1 pool test overload
```

*  If PAT is working, you should be able to connect the web service on the server (20.0.0.2) from the browser on multiple PC's
* To verify PAT, go to R1 and use this sh ip nat translations command.  It show how TCP ports are used to track connections in the  NAT Table :
* on. PC0, go to desktop, go to command prompt, 
```
ping 20.0.0.2
```

* on. Router 1 cli,
```
(exit from config)
R1#show ip nat translations
```


