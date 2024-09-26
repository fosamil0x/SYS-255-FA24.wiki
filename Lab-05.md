# Lab 05
## ADDS Group Policy + Exam Prep
***
### Work Summary
* This lab involved configuring basic group policies through Active Directory and Group Policy Management. I've briefly worked with group policy before, so it was nice to get a more significant crash course in it through this lab. 
### Group Policy Management
* This is the tool that is used for managing group policies. It allowed me to hide the recycle bin for users of a certain group and disable the ability to see who was recently logged in. Although these are simple changes, group policy is able to control tons and tons of different configuration options, all based on what user, group, or machine you are looking at. The possibilities are endless with this tool.
***
### Work Plan
* My plan to do this lab is to complete all the work that doesn't require service configurations during class on Wednesday. This includes setting up cabling, networking, users, and hosts. This stuff is not hard and does not require significant amounts of command line work, which means it shouldn't be too hard to crank out in a few hours. Once this is done, I will take a snapshot where everything is fine and dandy. Then, I will take on the services outside of class when I can use supporting documentation if needed.

### Study Plan
I have a few simple strategies to help me study for the test. Overall, I believe these strategies will help me complete the test on time and with everything the way that it should be. The ideas, in no particular order, are listed below.

1. Refer to this diagram:
<img width="760" alt="image" src="https://github.com/user-attachments/assets/8c211576-0b22-4739-b4f4-dbd52a4e34d7">

* This diagram is a basic outline of what my environment should look. It includes important information for each box, including the IP addresses, cabling, services, and user information that I will have to set up. 

2. Review previous lab submissions
* I have left notes for myself throughout my labs which explain my deliverables. Most of these explanations include any errors that I may have run into and how I resolved them. Reviewing these documents should help me remember things that went wrong and how to avoid or fix those issues if they happen again.

3. Review previous lab assignment instructions.
* This one is pretty obvious, but going over the materials that were given to complete the labs. This will help me prepare for the exam by reminding me of how I did things up to the point that we are at. 
***
### Tips from Eastman
* Allow [RFC 1918](https://tools.ietf.org/html/rfc1918) on PfSense after configuring
* DHCP and ADDS can be built in parallel (time saver!)
* In all cases, the netmask is 255.255.255.0
* 10.0.5.X/24 nmtui
* systemctl restart service
* firewall-cmd permanent and reload
* vSphere Network adapters --> “cabling”
* Close all Windows IP configuration windows for changes to take effect
* DNS records, refresh the page

### Useful Info
* Lab documentation in Canvas
* My lab submissions
* My tech journals