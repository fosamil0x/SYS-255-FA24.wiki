# Lab 0
## DHCP Configuration
***
### Work Summary
* This lab involved getting a Rocky OS Linux box to be a DHCP server. This involved installing the dhcp-server service, writing a config file for the service, allowing DHCP requests through the firewall, making the service start at boot up, and restarting the service. In addition to the DHCP setup, I also installed a service to help me with storing logs. This involved installing rsyslog, editing the config file of rsyslog, editing my DHCP config file, making rsyslog run at startup, and finally restarting both services. All of this was done using PuTTy from both my AD box and my wks01 box. This lab was definitely tougher than some of the others, but I enjoyed it a bit.
### DHCP
* DHCP is being used to lease an IP address to wks01-luc at the moment. Leases last one hour, which is something that I setup in the DHCP config file. I'm obviously not an expert on DHCP, but I was able to use Wireshark to learn more about how DHCP works. Essentially, there are 4 main messages that occur when an address is assigned. They are known as DORA, or Discover, Offer, Request, Acknowledge. I have broken down each of these messages below.

* **Discover** is when the client (wks01-luc) is trying to find the DHCP server. It sends out a  broadcast in an effort to get an IP address from the DHCP server. This broadcast is received by the DHCP server. In Wireshark, this looks like the following: 
<img width="1078" alt="image" src="https://github.com/user-attachments/assets/04e2d932-423b-48f4-a9a7-6638027afdbe">

This shows that my workstation is trying to request an address. The source IP address is 0.0.0.0 because the machine doesn't currently have an address, while the destination IP address is 255.255.255.255 because it is broadcasting. Additionally, we are able to see the hostname that this request is associated with and the IP address that is being requested.

* **Offer** is when the DHCP server offers (shocker) an IP address to the client that requested an IP address. An example of this packet in Wireshark can be seen below:
<img width="481" alt="image" src="https://github.com/user-attachments/assets/19ddc96e-f2ab-4575-ab75-4de10abfa2c0">

This offer has a ton of information, including the IP address being offered, the lease time of the offered IP address, the DHCP server's IP address, the domain name server's IP address, and the domain name. 

* **Request** is when the client responds to the offer and asks the DHCP server for the offered address. In Wireshark, this would look like the screenshot below:
<img width="582" alt="image" src="https://github.com/user-attachments/assets/bdb953c5-9aea-4326-99d0-02b56686073a">

This packet shows the IP address that is being requested, the hostname of the client that is making the request, and the fully qualified domain name of the client.

* **Acknowledge** is the last step, in which the DHCP server acknowledges the request and finally leases the IP address to the client. The screenshot below shows what this looks like in Wireshark:
<img width="406" alt="image" src="https://github.com/user-attachments/assets/6cc00b8e-d939-45dc-be2f-b8713aba04b7">

This looks fairly similar to the **Offer** that was made previously because it's all the same information. This includes the DHCP server's IP address, the lease time, the domain name server, and the domain name, as well as some additional information regarding the lease.

***
### Issues I Had
* Relying on lab instructions. There are a few commands that required a bit of elbow grease in order to get them to work properly. Specifically, in order to view DHCP logs, I was supposed to run  `sudo cat /var/log/messages | grep wks01-luc`. This command did not work initally, but after some investigating, I found out that Rocky does not store logs here by default. In order to do this, I installed another service called rsyslog. After properly configuring this service, and then restarting both rsyslog and dhcp-server, I was able to get my logs to show up in the correct location of /var/log/messages.
* Keeping track of what box I'm on. Where both wks01 and my AD machine look so similar, I had a hard time keeping track of what machine I was on. This didn't cause any significant issues, but it is definitely something to watch out for in the future.
***
### New Concepts
* Configuring DHCP! This was completely new to me, but it gave me a good grasp on what DHCP is and how it works. Through configuring the service and viewing packets in Wireshark, I feel like I have a solid foundational understanding of DHCP.
* Rocky OS! I'm also working with it a little bit in SEC-260, but it is proving to be a challenge still. I'm enjoying what I'm learning so far, but still adjusting for sure.
* SSH! SSH is a way to connect from one box to another. This can allow remote access from one machine to another. It was cool to try this out in this lab to connect to my DHCP box from my Workstation box.
### Useful Links
* [Rocky OS Networking Help](https://forums.rockylinux.org/t/testing-network-service-not-found/2457)
* [Rocky OS Network Configuration](https://www.techrepublic.com/article/set-ip-rocky-linux/)
* [Making a Wheel User](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-rocky-linux-8-quickstart)
