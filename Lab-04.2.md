# Lab 04.2
## Securing SSH
***
### Work Summary
* This lab involved changing the configuration of SSH to no longer allow root to login via SSH or PuTTY. This was done by making a simple edit to a config file
### Why secure SSH?
* SSH can be a very powerful tool, especially if you are able to access a machine remotely as the root user. It's good practice to make sure that you cannot login using SSH as the most powerful user on a system, which is why we did this lab.

### Setting Things Up
* To make it so that root could not login to ssh, I did the following:
1. Edit the SSH configuration file:
Open the SSH daemon configuration file using a text editor with root privileges:
`sudo nano /etc/ssh/sshd_config`

2. Disable root login:
Find the line that says PermitRootLogin and change it to:
`PermitRootLogin no`
If the line is commented out (starts with #), remove the # to uncomment it.

3. Save and exit the file:
In nano, press Ctrl+X, then Y, then Enter to save and exit.

4. Restart the SSH service:
To apply the changes, restart the SSH service:
`sudo systemctl restart sshd`

***
### Issues I Had
* Viewing logs. I had issues trying to find logs to verify that I had followed my steps correctly. Since I was using Rocky Linux, the command that I was looking for was `journalctl -u sshd`. Once I used this command, I was able to validate my work. See the screenshot below for a visual representation of what I am talking about:
<img width="624" alt="Screenshot 2024-09-23 at 6 36 36 PM" src="https://github.com/user-attachments/assets/1ff76544-d415-4b0c-81c9-960b9dde2911">

***
### Useful Links
* [SSH RFC](https://datatracker.ietf.org/doc/html/rfc4253)