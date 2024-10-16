# Lab 07
## DHCP Is Down!
***
### Work Summary
* This lab involved configuring our Windows Core Server to act as a DHCP server. This was done using our ADDS box by installing a DHCP Server on FS01 and a remote management tool on AD02. All of this happened because someone stole my DHCP server. Before anything, I also configured a static IP address on WKS02 in an effort to put a band aid on the problem. 
### The Process
* The steps below outline how I was able to install and configure everything related to DHCP that I would need for this lab:
1. In Server Manager, I added a new feature under RSAT for DHCP to AD02.
2. After that finished installing, I added a new role to FS01 for the DHCP Server. 
3. Once both of these things were installed, I clicked on FS01 in Server Manager and then clicked on DHCP Manager.
4. I clicked on DHCP and added FS01 as a server.
5. Under IPv4, I added a new scope. In this scope, I set things up so that it matched the configuration from before. 
6. To make sure that everything worked, I released and renewed my IP address on WKS02 and ran ipconfig /all

***
### Useful Links
* [RSAT](https://www.techtarget.com/searchwindowsserver/definition/RSAT-Microsoft-Remote-Server-Administration-Tools#:~:text=RSAT%20(Remote%20Server%20Administration%20Tools)%20refers%20to%20a%20set%20of,server%20management%2C%20maintenance%20and%20optimization.)
* [DHCP In Windows](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)