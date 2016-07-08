![Router IR829GW](http://www.cisco.com/c/dam/en/us/products/collateral/routers/829-industrial-router/datasheet-c78-734981.docx/_jcr_content/renditions/datasheet-c78-734981_0.jpg)
# Guide to transform Cisco IR829 router into an Access Point

A Cisco router can act as a simple access point router, like the one at your home. Some CLI commands must be executed before this can be possible.

We will connect through serial port and use the following variables
**SSID** (what the router broadcasts as a name): **WYLIODRIN**
**Password** (what the wireless password will be): **password123**
**Network** : **192.168.7.0/24**
**Gateway** : **192.168.7.1**
**Channel** : 1

#### Change the SSID and password as needed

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
`IR800(config)# ` **interface vlan1** | Exit to global configuration mode
`IR800(config-if)# ` **ip address 10.10.0.30 255.255.255.0** | Exit to global configuration mode
`IR800(config-if)# ` **no shutdown** | Exit to global configuration mode
`IR800(config-if)# ` **exit** | Exit to global configuration mode
`IR800(config)# ` **interface range gigabit1-4** | Exit to global configuration mode
`IR800(config-if-range)# ` **switchport mode access** | Exit to global configuration mode
`IR800(config-if-range)# ` **switchport access vlan 1** | Exit to global configuration mode
`IR800(config-if-range)# ` **end** | Exit to global configuration mode
`IR800# ` **service-module wlan-ap0 session** | Exit to global configuration mode

Now we are connected through telnet to the AP's console, a whole new environment with the same IOS commands.

After we press **Enter** once, we will be presented with a login to AP console prompt.
The default username is **cisco** and the default password is **cisco**.

Command | Purpose
:---:|:---:
`ap# ` **enable** | Exit to global configuration mode
`ap(config)# ` **configure terminal** | Exit to global configuration mode
`ap(config-if)# ` **dot11 ssid WYLIODRIN** | Exit to global configuration mode
`ap(config-ssid)# ` **authentication open** | Exit to global configuration mode
`ap(config-ssid)# ` **guest-mode** | Exit to global configuration mode
`ap(config-ssid)# ` **exit** | Exit to global configuration mode
`ap(config)# ` **int dot11radio 0** | Exit to global configuration mode
`ap(config-if)# ` **ssid WYLIODWRIN** | Exit to global configuration mode
`ap(config-if)# ` **channel 1** | Exit to global configuration mode
`ap(config-if)# ` **no shutdown** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config)# ` **ip dhcp excluded-address 192.168.7.1** | Exit to global configuration mode
`ap(config-if)# ` **ip dhcp pool WIRELESS** | Exit to global configuration mode
`ap(dhcp-config)# ` **network 192.168.7.0 255.255.255.0** | Exit to global configuration mode
`ap(dhcp-config)# ` **default-router 192.168.7.1** | Exit to global configuration mode
`ap(dhcp-config)# ` **exit** | Exit to global configuration mode
`ap(config)# ` **bridge 1 protocol ieee** | Exit to global configuration mode
`ap(config)# ` **bridge 1 route ip** | Exit to global configuration mode
`ap(config)# ` **int dot11radio 0** | Exit to global configuration mode
`ap(config-if)# ` **bridge-group 1** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config)# ` **int bvi1** | Exit to global configuration mode
`ap(config-if)# ` **ip address 192.168.7.1 255.255.255.0** | Exit to global configuration mode
`ap(config-if)# ` **no shutdown** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode

Now the Router will have wireless enabled and open for anyone to connect.

We can put a password on it (WPA2-PSK - the most secure protocol to date for wireless).
Execute the following oh the AP:

Command | Purpose
:---:|:---:
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode
`ap(config-if)# ` **exit** | Exit to global configuration mode



