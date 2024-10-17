# Lab 08.2
## Apache Install and Firewall Config
***
### Work Summary
* This lab involved installing an Apache (httpd) service on a web server box and configuring the firewall to let it run on port 80 or 443. Overall, this was very very similar to what I have done in SEC 260, so I didn't have too bad of a time with this.   
### The Process
* The steps below outline how I was able to install apache for this lab:
1. Install httpd on web01
2. Create a file in /var/www/html called index.html to be the landing page of your webpage
3. Enable and start httpd

* Once I got my httpd service up, I added both 80/tcp and 443/tcp to my firewall. This ensured that I could connect to the web server. I did this by using the commands `firewall-cmd --permanent --add-port=80/tcp` and `firewall-cmd --permanent --add-port=443/tcp`.

* Some ways to spot check throughout are:
1. Run firewall-cmd --list-all to make sure ports are open and added properly
2. Check if you can access the webserver by hostname and/or by IP address depending on what is necessary.
 
***
### Useful Links
* [Apache documentation](https://httpd.apache.org/docs/)
* [Using firewall-cmd](https://firewalld.org/documentation/man-pages/firewall-cmd.html)