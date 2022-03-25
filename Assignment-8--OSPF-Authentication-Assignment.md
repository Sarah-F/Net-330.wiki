Go to West-Router Click cli
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

Go to East-Router Click cli
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

Data center Router Click cli
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/1
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) exit
#(config) interface g0/2
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```

Border Router Click cli
```
#enable
#configure terminal
#(config) interface g0/0
#(config-if) ip ospf message-digest-key 1 md5 password
#(config-if) router ospf 1
#(config-router) area 0 authentication message-digest
```