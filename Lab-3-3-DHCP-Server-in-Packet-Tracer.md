How to create pools
* go to the server you created and labeled DHCP-01
* Go to the Services tab and select DHCP
* Enable DHCP by clicked the on button next to the service section
* Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs

Working with serverPool
* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0

Assigning ip helper addresses
* Go to the east-core-switch cli
* #enable
* #config t
* #interface vlan 100
* #ip helper-address 10.34.100.2
* Repeat steps for each user vlan


Any issues you encountered