# Lab 08.1
## Linux Domain Join
***
### Work Summary
* This lab involved installing realmd on a web server machine to join it to our domain. This was a fairly simple process that only used a few commands.  
### The Process
* The steps below outline how I was able to install realmd for this lab:
1. Using SSH on AD into my web vm, I used the following command to install realmd as instructed by the lab: 

`yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

2. After that finished installing, I used the command below to join my luc.local domain:

`realm join --user=DOMAIN-ADMIN-USERNAME@DOMAIN_NAME.LOCAL DOMAINNAME.LOCAL`

It's important to note that I tried doing this without capital letters at first and it did not work. After some light research, I found that it expects you to be using all uppercase. 

After this command, I put in the password for my domain admin and that was it! If you want to verify that it worked, you can run `realm list` to verify that you have joined properly. Another way to verify that this worked is by checking if the machine that you joined is now in the Computers OU in Active Directory Users and Computers.

Being able to join a Linux machine to a Windows domain is super helpful; mostly because it means you could use either OS in a domain for whatever you may find necessary!
 
***
### Useful Links
* [realmd Documentaion](https://www.freedesktop.org/software/realmd/)
* [More realmd Documenation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/windows_integration_guide/ch-configuring_authentication)