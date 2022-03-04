Lab 6-3 NAT LAB 3- Champlain Example Lab

# Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.(45 POINTS)

## Configure interfaces
* on CC Border Router , 
* in cli:
```
Router>enable
Router#configure terminal
Router(config)#hostname CC Border Router
CC Border(config)#interface fastethernet 0/0
CC Border(config-if)#ip address 192.168.100.1 255.255.255.0
CC Border(config-if)#no shutdown
CC Border(config-if)#exit
CC Border(config)#interface fastethernet 0/1
CC Border(config-if)#ip address 219.93.144.1 255.255.255.0
CC Border(config-if)#no shutdown
CC Border(config-if)#exit
```

## Configure PAT on Router 1
* 1. Define "Inside" and "Outside" interfaces
```
CC Border(config)#interface fastEthernet 0/0
CC Border(config-if)#ip nat inside
CC Border(config-if)#exit
CC Border(config)#interface fastEthernet 0/1
CC Border(config-if)#ip nat outside
CC Border(config-if)#exit
```
* 2. Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use.
```
CC Border(config)#ip nat pool test 219.93.144.120 219.93.144.120 netmask 255.255.255.0
```
* 3. Create an access-list that defines which internal IP's can use the Public IP pool test
```
CC Border(config)#access-list 1 permit 192.168.1.0 0.0.0.255
CC Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255
CC Border(config)#access-list 1 permit 192.168.7.0 0.0.0.255
```
* 4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.
```
CC Border(config)#ip nat inside source list 1 pool test overload
```

* If PAT is working, you should be able to connect the web service on the server from the browser on multiple PC's. To verify PAT, go to R1 and use this sh ip nat translations command. It show how TCP ports are used to track connections in the NAT Table:
* on. PC0, go to desktop, go to command prompt,
```
ping 192.168.18.2
```

* on. Router 1 cli,
```
(exit from config)
CC Border#show ip nat translations
```

# Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server(15 POINTS)

## Configure Routing:
On CC Border Router:
```
Router>enable
Router#configure terminal
CC Border(config)#ip route 192.168.7.0 255.255.255.0 219.93.144.2
```

## Configure Static NAT on CC Border Router
* Create the Static Rule:
```
CC Border(config)#ip nat inside source static 192.168.100.1 192.168.7.3
```

* on Burlington telecom server, select desktop, select command prompt
```
ping 192.168.7.3
```
