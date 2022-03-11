1. Used the IP table to configure the network (this means assigning IP addresses to the appropriate router interfaces)
2. Assigned ip to the East and West PC's from the appropriate network
3. Configure OSPF on all the routers: 

Go to West-Router
Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.11.1.32 0.0.0.3 area 0
#(config-router) network 10.11.40.0 0.0.0.255 area 0
```

Go to East-Router
Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.11.1.20 0.0.0.3 area 0
#(config-router) network 10.11.20.0 0.0.0.255 area 0
```

Data center Router
Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.11.1.0 0.0.0.7 area 0
#(config-router) network 10.11.1.20 0.0.0.3 area 0
#(config-router) network 10.11.1.32 0.0.0.3 area 0
```

Border Router
Click cli
```
#enable
#configure terminal
#(config)router ospf 1
#(config-router) network 10.11.1.0 0.0.0.7 area 0
```

```
all shit
#(config-router) network 10.11.1.0 0.0.0.7 area 0
#(config-router) network 10.11.1.20 0.0.0.3 area 0
#(config-router) network 10.11.1.32 0.0.0.3 area 0
#(config-router) network 10.11.20.0 0.0.0.255 area 0
#(config-router) network 10.11.40.0 0.0.0.255 area 0
```