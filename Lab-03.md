# Lab 03
## Linux + DHCP Prep
***
### Work Summary
* This lab involved getting a Rocky OS Linux box ready for an upcoming DHCP Lab. This involved cabling the box in vCenter, configuring network settings in a command line, adding DNS records, and testing connectivity. This lab was also gave me a chance to work with SSH from a Windows machine to connect to my soon-to-be DHCP box.
### Linux
* Linux is pretty cool so far. The Rocky OS box is entirely command line, so I'm enjoying learning how to navigate directories, create files, and configure network settings without using much of a GUI. I've also enjoyed learning about the structure of Linux. For example, I wasn't familiar with the Wheel system before, which essentially Linux's version of administrators in Windows. I was also unaware of using "man" in the command line on a Linux machine. Although it is a bit dry, using "man" proved to be useful for understanding what was going on when running different commands.
### DHCP
* I did not mess around with DHCP yet, but I am vaguely aware of it's purpose already. From what I understand, DHCP, or Dynamic Host Control Protocol, is responsible for assigning IP addresses dynamically. It allows users to use IPs like licenses for a given period of time. I imagine that we will be configuring this for our Workstation machines, as it would be horrible to do this on my AD/DNS box.
***
### An Issue I Had
* Network Configurations. I found out the hard way that I am definitely more used to using Windows' GUI for configuring network settings manually. I had to review the network configuration for the DHCP box multiple times to make sure things were done correctly. Some things that I missed were setting a subnet mask, setting the IPv4 address to work with the manual configuration I provided, and restarting the network service. The manual configuration issue and subnet mask were easy enough to fix, as I just edited the configuration settings. As for the network service not restarting, I needed to use a different command than the one provided. The one that worked for me was `systemctl restart NetworkManager.service`. 
***
### New Concepts
* New Linux Commands! I learned a few new commands from this lab. One that I expect to be very useful is `cd ~`. This brings you to the home directory, which can help you stay grounded while working in the command line. Another command that I learned was `man`. This gives you a manual about a given command that can be used in a terminal. If you can't find the right documentation about a command, the man page should have it. Another command that I learned in this lab was `ls -l`. This lists the files in a longer form, which gives more information about each file. This could be useful for finding out whether or not a user is able to read, write, or modify a given file. A final command that I learned was `groups`. This tells you what groups your user is a member of. Similar to the previous command, this could help explain what permissions you have under the user that you are logged in as.
* Rocky OS! I'm also working with it a little bit in SEC-260, but it is proving to be a challenge still. I'm enjoying what I'm learning so far, but still adjusting for sure.
* SSH! SSH is a way to connect from one box to another. This can allow remote access from one machine to another. It was cool to try this out in this lab to connect to my DHCP box from my Workstation box.
### Useful Links
* [Rocky OS Networking Help](https://forums.rockylinux.org/t/testing-network-service-not-found/2457)
* [Rocky OS Network Configuration](https://www.techrepublic.com/article/set-ip-rocky-linux/)
* [Making a Wheel User](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-rocky-linux-8-quickstart)
