![Router IR829GW](http://www.cisco.com/c/dam/en/us/products/collateral/routers/829-industrial-router/datasheet-c78-734981.docx/_jcr_content/renditions/datasheet-c78-734981_0.jpg)
# Guide to deploy Wyliodrin to Cisco IR829GW

## Cisco Router Basics

Cisco Routers are special devices whose main job is to get traffic from one of their interface, process it, and based on what commands were given to the device previously, to drop the traffic or **route** it through another interface.

Cisco Routers use a special operating system (Examples of operating systems : Microsoft Windows, Linux, Mac OS, Android) called **IOS**. This operating system specializes in dealing with huge amounts of data and parallel processing for each interface.

Every Cisco Router with **IOS** has an internal **console/terminal** akin to Linux. In order to access it we have to connect to the router through one of its many ports: 
* Serial 
* Fast Ethernet 
* Gigabit Ethernet 
* 3G 
* 4G 
* Console

When a router is bought brand new, none of its interfaces are configured with IP addresses, so we are unable to use SSH or Telnet to gain access to the internal terminal.

Our only option is to use the Console port which doesn't require any address to work (the Console port is always available for connection in case we misconfigure the router).

The console port jack varies from router to router. It can be any of:
* RJ-45
* Mini USB type B
* DB-25
* DB-9

**IOX** is an extension of the **IOS** which allows the router to run two separate operating systems at the same time: Cisco's **IOS** and a flavor of Linux called **Yocto Linux**.

## Cisco Terminal Basics

Cisco terminal runs in one of four **modes** which are presented in the following table:

Terminal Mode | Access Method | Prompt | Exit Method | Linux Console Similarity
:---:|:---:|:---:|:---:|:---:
User EXEC | Enter into terminal | `Router> ` | Use **logout** command | Normal user
Privileged EXEC | From user EXEC mode, use the **enable** command | `Router# ` | Use **disable** command | Root user
Global configuration  | From privileged EXEC mode, use the **configure terminal** command | `Router(config)#  ` | Use **end** command | Root user who makes system changes
Localized configuration | From global configuration mode, use specific commands | `Router(config-if)# `<br> `Router(config-subif)# ` | Use **exit** command to return to global configuration<br>Use **end** command to return to privileged EXEC mode | Root user who makes specific system changes

There are 2 keys that help us find a command faster:
*? (Question Mark)
*TAB

Pressing **?** shows current commands that can be executed by completing the current line and at the same time, the arguments we can pass to run that command.

Pressing **TAB** completes the current line with the only command/argument accepted (it works just like the **TAB** in Linux).

## Connecting to the Cisco IR829GW Router

Requirements:
* Computer running Linux
* USB male-male cable (one end **A** - classic, the other **mini B**)
* Cisco IR829GW Router

<img src="http://c.shld.net/rpx/i/s/i/spin/image/spin_prod_898267412??hei=64&wid=64&qlt=50" width="200" height="200">

######1. Connect the USB cable from the console port of the router to the computer

######2. Open a Linux terminal window on the computer.

######3. To connect through console line to the Cisco Router we use the command
```bash
sudo screen /dev/ttyUSB1 9600
```
(The router boots slowly, so it will take a while from plugging it in to actually giving it commands.)

######4.We will reach a prompt `IR800> ` which means that we successfully connected to the IOS console in user EXEC mode.