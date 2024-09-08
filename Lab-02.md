# Lab 02
## ADDS + DNS Role
***
### Work Summary
* This lab involved setting up ADDS and DNS using Server Manager in a small LAN. Mainly, I configured the device with the correct networking information, renamed the device, tested connectivity, and installed ADDS. This process taught me about how to use Server Manager on a Windows machine and some of the necessary steps for configuring Active Directory in a domain.
### AD and DNS
* Active Directory (ADDS, AD) is a Windows service that allows administrators to manage accounts within a domain. This means creating and removing users, adding and removing devices, and enforcing group policies. Since AD was a backbone of this lab, I imagine that I'm only just getting started with this program.
* Domain Name System is a significant component that AD relies on in a domain. It is what translates names to IP addresses and vice versa using forward and reverse lookups. As DNS was another major part of this lab, I take it that I will be gaining more practice with it in the near future.
***
### Issues I Had
* Logins. This lab involved a lot of different usernames and passwords. I found myself not being able to do things, or even worse, being able to do things that I shouldn't have been able to, because of the account that I was logged in to on a given machine. To prevent this from happening in the future, I found it useful to keep these passwords stored somewhere secure so that I could reference them throughout the lab. 
* IP Addresses. I found that I was mixing up IP addresses in this lab. This is likely due to the fact that two very important boxes from this environment (10.0.5.2 and 10.0.5.5) have similar addresses. In the future, it may be worth making the addresses more unique to avoid confusion.
***
### New Concepts
* DNS! I've heard of DNS before but I've never worked with it much. This lab was a great way to get into learning about how DNS uses forward and reverse lookups within a domain. It was also fun to learn about how these lookups occur, i.e. forward lookups resolving from name to IP address and reverse resolving from an IP address to a name.
### Useful Links
* [Active Directory](https://www.techtarget.com/searchwindowsserver/definition/Active-Directory)
* [DNS RFC 1034](https://www.ietf.org/rfc/rfc1034.txt)
* [DNS RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035)
