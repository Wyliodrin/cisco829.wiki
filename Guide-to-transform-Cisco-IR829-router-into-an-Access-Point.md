![Router IR829GW](http://www.cisco.com/c/dam/en/us/products/collateral/routers/829-industrial-router/datasheet-c78-734981.docx/_jcr_content/renditions/datasheet-c78-734981_0.jpg)
# Guide to transform Cisco IR829 router into an Access Point

A Cisco router can act as a simple access point router, like the one at your home. Some CLI commands must be executed before this can be possible.

We will connect through serial port and use the following variables
**SSID** (what the router broadcasts as a name): **WYLIODRIN**
**Password** (what the wireless password will be): **password123**
**Network** : **192.168.7.0/24**

####Change the SSID and password as needed

We will give 2 sets of commands. One for the Router, one for the integrated wireless access point(abbreviated from now on as AP).

##Commands for Router

Command | Purpose
:---:|:---:
`IR800> ` **enable** | Get to privileged EXEC mode
`IR800# ` **configure terminal** | Get to global configuration mode
`IR800(config)# ` **interface wlan-ap0** | Enter configuration mode for VLAN 100
`IR800(config-if)# ` **ip add 10.21.0.20 255.255.255.0** | Force the VLAN to take IP addresses from the DHCP capable device
`IR800(config-if)# ` **no shutdown** | Make sure the VLAN interface is up
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode

