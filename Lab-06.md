# Lab 06
## Server Core and Remote Admin Tools
***
### Work Summary
* This lab involved configuring a Windows Core Server to act as a file server. This was done using our ADDS box, which isn't the best practice, but for this lab it's ok. In addition to the configuration, I joined the box to my domain and set up a shared folder that can only be accessed by members of a certain group. Additionally, that folder automatically shows up as the S: drive in File Explorer for those users. This was done using Group Policy Management, a tool that I worked with in my previous lab. 
### Group Policy Management
* This is the tool that is used for managing group policies. It allowed me to give access to a shared folder for any member of a "Sales-Users" group. I also was able to make it so that the folder automatically shows up as the S: drive for those users. One thing to note is that you need an existing OU structure to do this. Mine just has an Organizational Unit for SYS255, with OU's of Computers, Users, and Groups under the SYS255 OU. After that, I created users Alice and Bob in the Users folder. I then created my Sales-Users group and made Alice a member. With that all in place, I was able to set up the shared folder and S: drive. Here's how I did it:
1. In Group Policy Management, I created a new GPO in the SYS255 OU and named it Mapping S: Drive. Make this name something that clearly states the purpose of this policy.
2. I opened this policy and right clicked it to select Edit. This opens Group Policy Management Editor. 
3. I navigated to User Configuration > Preferences > Windows Settings > Drive Maps.
4. I set the action to Create so that it would make the new drive. For the file path, I used "\\fs01-luc\Sales2". I also checked the box that says "Reconnect" so that it would reconnect at logon. Additionally, I set the label to say Sales Share and assigned the drive letter to be S:. Then hit apply.
5. Currently, the drive is accessible to everyone, but we can make it so that only certain users, groups, or computers can access it. I went from the General page where I just put in all that info to the Common page to put that into place. I checked the box that says Item-Level Targeting and then clicked on Targeting. 
6. I then selected New Item and clicked on Security Group towards the end of the list of options. I clicked on the box next to the Group box and searched for Sales-Users. After adding it, I hit Ok and hit apply. This completes the process. 
A useful video that I found to explain this process is available [here](https://www.youtube.com/watch?v=ZO6yh5hix-c).
***
### Windows Core OS
* The File Server that we are using is running Windows Core. This is a pretty bare bones OS, using a command line that looks pretty similar to Rocky and other CLI based Linux OS's. I enjoyed working with it using sconfig. sconfig was how I was able to configure networking information and join the domain within the File Server machine. This tool looks similar to our pfsense firewalls, as it displays a bunch of information in a numbered list. Using the numbers, you are able to change configurations that can allow the machine to do various things. Overall, I am curious about this OS and interested in using it more throughout the remainder of the course.

### RSAT
* Remote Server Administration Tools is a set of tools and features that Microsoft uses to allow remote control of a server. This was how I was able to make the fs01 box an actual file server. Aside from file server stuff, RSAT has some very useful tools, like Remote Desktop services, Powershell cmdlet modules, DHCP Management, Network Shell, and more. I only scratched the surface of what RSAT can do with this lab, but I hope to learn more in future labs. One thing worth mentioning is that remote access should be taken pretty seriously. This means making sure that security does not fall by the wayside just because you are focused on remotely accessing everything in an environment. 

### UNC
* Something that was completely new to me from this lab is UNC, or Universal Naming Convention. This uses \\ to depict the name of a given path. For example, the path for my fs01 box was \\fs01-luc\Sales2, rather than using anything related to a drive letter or IP address despite not being local to the machines that are accessing it. Additionally, UNC does not use DNS because it is a universal naming convention; it does not need to resolve a universal name. 

### SMB
* New protocol! SMB or Server Message Block is a client-server based protocol used for shared access to files and directories. This is one piece of what allows the Sales-Users group to access the shared drive. This protocol operates on port 445 and is very popular with enterprise networks. Overall, I imagine that this is far from the last time that I have interacted with this protocol.
***
### Useful Links
* [RSAT](https://www.techtarget.com/searchwindowsserver/definition/RSAT-Microsoft-Remote-Server-Administration-Tools#:~:text=RSAT%20(Remote%20Server%20Administration%20Tools)%20refers%20to%20a%20set%20of,server%20management%2C%20maintenance%20and%20optimization.)
* [SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
* [UNC](https://www.techtarget.com/whatis/definition/Universal-Naming-Convention-UNC#:~:text=The%20term%20Universal%20Naming%20Convention,Tap%20to%20unmute)