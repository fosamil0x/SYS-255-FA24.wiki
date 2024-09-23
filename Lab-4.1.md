# Lab 04.1
## Linux File Permissions
***
### Work Summary
* This lab involved messing with file permissions in Linux. This involved creating users, creating groups, assigning users to groups, and changing the permissions of files and directories. These assignments were arbitrary, but the process of configuring things could apply in the future.
### File Permissions
* File permissions basically means who is allowed to read, write, and execute files or directories. This is shown in linux in a format like this:
![image](https://github.com/user-attachments/assets/b707214e-c9e3-4ec7-bf4d-7d3246fdc652)

### Setting Things Up
* The following commands were what I used to complete this lab. I have added a description of what each code does next to it. All of these commands were done as the root user.

`useradd username` will add a user called "username"

`passwd username` will allow you to set a password for the user called "username"

`groupadd group` will create a group called "group"

`usermod -aG group username` will add the user "username" to the group called "group"

`chown username:group /home/path_to_text/text.txt` will change the ownership of a file to the user "username" and the group "group"

`chmod 777 /home/path_to_text/text.txt` will change the permissions of a file. Similarly, `chmod 777 /home/path_to_text` will change the permissions of the directory. In this case, the 777 is what determines what the permissions are. The first digit represents the owner of the file. The second digit represents the group that the owner of the file or directory are from. The third digit represents others, or other users on the machine. 777 would allow everyone to read, write, and execute the file/directory (which is bad). The permissions matter based on what the file or directory is. Use this image below in order to help understand how the numbers work:

![image](https://github.com/user-attachments/assets/f1f28d24-050b-4718-aea1-ef62723622ef)

***
### Issues I Had
* Keeping track of who I am logged in as. This proved to be annoying, but not a major issue. In the future, it wouldn't hurt to run a whoami every so often to keep track of what user I am.
***
### Useful Links
* [File Permissions Guide](https://www.geeksforgeeks.org/how-to-set-file-permissions-in-linux/)
* [File Permissions Explained](https://www.redhat.com/sysadmin/linux-file-permissions-explained)