Deliverable - Notes

* Plug in the switches to desktop
* Open Device manager, look for serial port/connection, check COM ports, open up PuTTY and configure serial settings according to the lab document.
* Erase current vlans from switch (write erase + reboot switch)

* For hostname
* #hostname west-mls
* …
* Go to cli and name vlans
```
enable 
config t
(config)#vlan 100
(config-vlan)#name West-Clinic
(config)#vlan 110
(config-vlan)#name West-Admin
```

* Configure trunk ports to the edge switches
* Plug ethernet cables from the west multilayer switch to the north west wing switch and the south west wing switch
* -Before setting switchport trunk mode, you need to configure the “encapsulation”
```
#interface gigabitEthernet1/0/1
#switchport trunk encapsulation dot1q
#switchport mode trunk
To save configuration
#copy run start
```

* Configure North and South edge switches
* Go to cli and name vlans
```
enable 
config t
(config)#vlan 100
(config-vlan)#name West-Clinic
(config)#vlan 110
(config-vlan)#name West-Admin
```

* Assign Access ports
```
(config)interface range GigabitEthernet2/0/x-y (x is the first port and y is the last port) (automatically enters you into "config-if-range" mode)
(config-if-range)switchport mode access vlan x (x is the VLAN number)
```

* go to cli
```
(config)interface range FastEthernet 0/10-19
(config-if-range)switchport access vlan 100
exit
(config)interface range FastEthernet 0/20-29
(config-if-range)switchport access vlan 100
exit
```

1. How to Console into Switch:
* After downloading PuTTY, connect the console cable with Cisco Router or Switch, double click putty.exe to execute it. Expand Connection > Serial. Enter the port number inside the "Serial line to connect to" text box. During the lab, the port number was COM4 (and COM5 after disconnect/reconnect). The port number may be different on your computer but can be found by clicking COM & LPT and checking the COM port within Device Manager. Enter the correct port number when you connect from your computer. Enter other values, also as shown below.
* * Bits per sec: 9600 (depends on the device you're connecting to)
* * Data bits: 8
* * Parity: none
* * Stop bits: 1
* * Flow control: none (depends on the device you're connecting to)
* * Referenced: How to Use Putty Terminal Emulator to Configure, Monitor or Manage a Cisco Router or Switch, https://www.omnisecu.com/cisco-certified-network-associate-ccna/how-to-use-putty-to-configure-or-monitor-a-cisco-router-or-switch.php#:~:text=1)%20After%20downloading%20PuTTY%2C%20connect,is%20COM4%20in%20below%20example 
2. Any new Cisco configuration commands you learned (e.g., hostname, trunking, adding VLANs…) 
* We learned how to flash a cisco switch with #del:?
* We learned how to do many of the required commands for setting up VLANs, they were  similar to what we have been doing in packet tracer
* We learned how to trunk within side of the CLI and not just the GUI in Packet Tracer
3. Any troubleshooting/issues you ran into and how they resolved
* PASSWORDS ON CISCO SWITCHES = BAD TIME IF TRYING TO USE!!!!


