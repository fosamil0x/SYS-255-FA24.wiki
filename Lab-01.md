# Lab 01 | Environment Setup
## Virtual Firewall and Windows 10 Configuration
***
### Work Summary
This lab involved getting the basics of our vCenter environments up and running. This mostly involved configuring a firewall, getting a workstation up and running, and testing the ability of both machines to connect properly. All of this occurred in vCenter. There were plenty of things that were new to me in this lab, including setting up a firewall, using flags when using commands in cmd/powershell, and creating a local administrator account on a windows machine. Nothing in this lab proved to be too difficult, but there were plenty of places where small mistakes could mess things up.

### Work Details
<img width="1279" alt="Screenshot 2024-09-01 at 4 46 52 PM" src="https://github.com/user-attachments/assets/67a4b1fc-12a1-4ff1-985f-24ff811c69d1">

* I used my firewall VM to configure WAN (em0) and LAN (em1) interfaces with IP addresses. I was able to test the connectivity of my firewall, and whether or not my DNS was working, by pinging champlain.edu.

<img width="828" alt="Screenshot 2024-08-29 at 2 25 57 PM" src="https://github.com/user-attachments/assets/57b58e19-ebd1-4878-ab4a-7ccb05f88a4a">

* On my workstation, which is connected to the LAN from my firewall, I used powershell to run some simple commands. These commands allowed me to see what my hostname was and what my device's name was, as well as pinging a domain and define important IP addresses for the machine. All of this worked because I manually added a new admin account, changed the name of the device, set a static IP address, and set a preferred DNS.

***
### New Concepts

* One new thing for me from this lab was flags. Whenever I’ve used cmd or powershell, I have noticed that there are a bunch of different flags which can alter how a command is run. Despite seeing them a few times, I’ve never really poked around with any of them. This lab gave me a chance to try out a few and see why they can be so useful. For example, using -h (insert number here without the parentheses) with tracert will limit the amount of hops that tracert will do. By default, it will do 30 hops before stopping, so this can be useful for just determining the first few hops that packets take. Additionally, -n in Windows or -c in Linux can be used to determine the amount of pings that you want to send from your machine. This is great because Windows will do 4 before stopping, and Linux doesn’t stop unless you explicitly tell it to. Rather than dealing with that, you can make it so that the machine only performs 1 ping, which can greatly speed up the process of troubleshooting. 

* Another new thing for me was configuring a firewall. I know some people at the Leahy Center have used pfsense boxes for different scenarios and projects, but I had yet to configure one myself. I found the process to be pretty straightforward, and have confidence that I could do it again with little to no difficulty. That being said, I was not aware of the value of patience while setting up my firewall. I found myself speedreading MAC addresses or getting impatient with loading times during my setup process. These are things to avoid if possible. In the future, I intend on taking my time and focusing on each step more. It’s typically fastest to do things right once; on the first try. 

* Something else that I learned about from this lab was configuring a new local administrator account on a machine. Similar to my point above, I have seen people doing this at the Leahy Center, but I had not done it myself. Thankfully, the process isn’t too complicated. One hiccup that I did have here was that Windows kept saying that it was unable to find the group “administrator” when I tried to add my new local admin account to the administrator group from the account’s properties page. I was able to get around that by going to the group administrator’s properties page and adding my new local admin account from that window. 

* Although the terms were not new to me, I did not know that the terms “interface” and “network adapter” are basically the same thing. I learned that from this lab when going through setting up fw01 and the VM settings in vCenter.


### Lessons Learned
* Be patient and stay focused; there are lots of numbers, strings of text, and areas where I found myself going too quickly or carelessly. This ended up causing some issues, like misconfiguring an IP address in my firewall and spelling commands wrong. Save yourself time and do things right on attempt #1 by being patient.
* Flags are cool! using flags in cmd/powershell can be a great way to be more specific with your commands. This helped me optimize the work that I was doing, allowing me to stay focused on the more challenging aspects of this lab rather than spending time on little things that required less attention.