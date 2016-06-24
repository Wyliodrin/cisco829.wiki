![Router IR829GW](http://www.cisco.com/c/dam/en/us/products/collateral/routers/829-industrial-router/datasheet-c78-734981.docx/_jcr_content/renditions/datasheet-c78-734981_0.jpg)
### Guide to deploy Wyliodrin to Cisco IR829GW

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

Terminal Mode | Access Method | Prompt | Exit Method
:---:|:---:|:---:|:---:
User EXEC | Enter into terminal | `Router> ` | Use *logout* command
1 | 2 | 3 |4