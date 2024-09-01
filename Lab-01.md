# Lab 01 | Environment Setup
## Virtual Firewall and Windows 10 Configuration
***
### Work Summary
This lab involved getting the basics of our vCenter environments up and running. This mostly involved configuring a firewall, getting a workstation up and running, and testing the ability of both machines to connect properly. All of this occurred in vCenter. There were plenty of things that were new to me in this lab, including setting up a firewall, using flags when using commands in cmd/powershell, and creating a local administrator account on a windows machine. Nothing in this lab proved to be too difficult, but there were plenty of places where small mistakes could mess things up.

### Work Details
<img width="1279" alt="Screenshot 2024-09-01 at 4 46 52 PM" src="https://github.com/user-attachments/assets/67a4b1fc-12a1-4ff1-985f-24ff811c69d1">
* I used my firewall VM to configure WAN (em0) and LAN (em1) interfaces with IP addresses. I was able to test the connectivity of my firewall, and whether or not my DNS was working, by pinging champlain.edu.


### Lessons Learned
* Be patient and stay focused; there are lots of numbers, strings of text, and areas where I found myself going too quickly or carelessly. This ended up causing some issues, like misconfiguring an IP address in my firewall and spelling commands wrong. Save yourself time and do things right on attempt #1 by being patient.
* Flags are cool! using flags in cmd/powershell can be a great way to be more specific with your commands. This helped me optimize the work that I was doing, allowing me to stay focused on the more challenging aspects of this lab rather than spending time on little things that required less attention.