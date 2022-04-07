# Configure interfaces

## 1. Assign appropriate IP addresses to all router interfaces and the servers, make sure to make a note of the addresses as you will need to keep track of them
## 2. Assign default routes on Champlain and Middlebury Routers to point to VTEL
Hint: ip route 0.0.0.0 0.0.0.0 ...
* Go to Champlain Router, click cli
```
enable
configure terminal
(config)# ip route 0.0.0.0 0.0.0.0 216.93.144.1
```
* Go to Middlebury Router, click cli
```
enable
configure terminal
(config)# ip route 0.0.0.0 0.0.0.0 140.230.18.1
```
## 3. You should be able to ping from Champlain router to Middlebury router on Public ip's. Do not proceed until public ping is successful. Champlain to Middlebury private ip's should not be able to ping
* On Champlain router
```
ping 140.230.18.1
```
