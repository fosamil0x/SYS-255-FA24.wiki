# Lab 04
## DHCP Configuration
***
### Work Summary
* This lab involved getting a Rocky OS Linux box to be a DHCP server. This involved installing the dhcp-server service, writing a config file for the service, allowing DHCP requests through the firewall, making the service start at boot up, and restarting the service. In addition to the DHCP setup, I also installed a service to help me with storing logs. This involved installing rsyslog, editing the config file of rsyslog, editing my DHCP config file, making rsyslog run at startup, and finally restarting both services. All of this was done using PuTTy from both my AD box and my wks01 box. This lab was definitely tougher than some of the others, but I enjoyed it a bit.
### DHCP
* DHCP is being used to lease an IP address to wks01-luc at the moment. Leases last one hour, which is something that I setup in the DHCP config file. I'm obviously not an expert on DHCP, but I was able to use Wireshark to learn more about how DHCP works. Essentially, there are 4 main messages that occur when an address is assigned. They are known as DORA, or Discover, Offer, Request, Acknowledge. I have broken down each of these messages below.

### DORA
* **DISCOVER** is when the client (wks01-luc) is trying to find the DHCP server. It sends out a  broadcast in an effort to get an IP address from the DHCP server. This broadcast is received by the DHCP server. In Wireshark, this looks like the following: 
<img width="1078" alt="image" src="https://github.com/user-attachments/assets/04e2d932-423b-48f4-a9a7-6638027afdbe">

This shows that my workstation is trying to request an address. The source IP address is 0.0.0.0 because the machine doesn't currently have an address, while the destination IP address is 255.255.255.255 because it is broadcasting. Additionally, we are able to see the hostname that this request is associated with and the IP address that is being requested.

* **OFFER** is when the DHCP server offers (shocker) an IP address to the client that requested an IP address. An example of this packet in Wireshark can be seen below:
<img width="481" alt="image" src="https://github.com/user-attachments/assets/19ddc96e-f2ab-4575-ab75-4de10abfa2c0">

This offer has a ton of information, including the IP address being offered, the lease time of the offered IP address, the DHCP server's IP address, the domain name server's IP address, and the domain name. 

* **REQUEST** is when the client responds to the offer and asks the DHCP server for the offered address. In Wireshark, this would look like the screenshot below:
<img width="582" alt="image" src="https://github.com/user-attachments/assets/bdb953c5-9aea-4326-99d0-02b56686073a">

This packet shows the IP address that is being requested, the hostname of the client that is making the request, and the fully qualified domain name of the client.

* **ACK** is the last step, in which the DHCP server acknowledges the request and finally leases the IP address to the client. The screenshot below shows what this looks like in Wireshark:
<img width="406" alt="image" src="https://github.com/user-attachments/assets/6cc00b8e-d939-45dc-be2f-b8713aba04b7">

This looks fairly similar to the **Offer** that was made previously because it's all the same information. This includes the DHCP server's IP address, the lease time, the domain name server, and the domain name, as well as some additional information regarding the lease.

### Other DHCP Flags

* **INFORM** is the message that occurs when a client already has an IP address and is requesting more configuration information from the server. The client also is not trying to change the IP address that it already has. This means that the source of this packet will be the client's IP address. This message is often followed by a DCHPACK message, in which the DHCP server would provide the requested configuration information. One thing to note is that this ACK message won't include a leased IP address because the client already has an IP address leased to it. An image below shows what a request for more information looks like from a DHCPINFORM message:

![image](https://github.com/user-attachments/assets/f7da2319-730e-4c39-8fe9-c97b52fd4f30)

[Image Source](https://www.neowin.net/forum/topic/1261230-dhcp-ack-packets-spamming-the-network/)

* **RELEASE** is the message that happens when a client gives up its lease voluntarily. These messages do not cause the server to send an ACK because a new lease is not created from them. A client can renew their lease if they want to, but it is not required. The client of this packet will now have an IP address of 0.0.0.0 because they are giving up their IP address. An example of a DHCPRELEASE packet can be seen in the screenshot below:
<img width="1363" alt="image" src="https://github.com/user-attachments/assets/0da6797f-d734-41a4-967e-c70aa83d9e20">

[Image Source](https://www.youtube.com/watch?v=CPKIZUjyS7s)

* **NAK** is the message that happens when a client requests an invalid IP address. The server tells the client that the address is not valid, and sends a DHCPNAK message. This means that the client must request a new address; one that is valid. A DCHPNAK message can help you figure out what went wrong by looking into IP address conflicts, expired leases, a client requesting an invalid IP address, or server configuration issues. The issue could lie elsewhere, but these are good places to start. The video link below provides more of a visual description of what DHCPNAK looks like: 

[DHCPNAK Video](https://www.youtube.com/watch?v=BFP20O_qg48)

* **DECLINE** is the message that happens when a client tells the server that it cannot accept an address. This is because the address being offered is one that is already in use. DHCPDecline messages often indicate IP conflicts or misconfigured DHCP scopes. Details of this packet should help indicate what went wrong. The video link below provides more of a visual description of what DHCPDECLINE looks like: 

[DHCPDECLINE Video](https://www.youtube.com/watch?v=5GDKKKE7VFU)

***
### Issues I Had
* Relying on lab instructions. There are a few commands that required a bit of elbow grease in order to get them to work properly. Specifically, in order to view DHCP logs, I was supposed to run  `sudo cat /var/log/messages | grep wks01-luc`. This command did not work initally, but after some investigating, I found out that Rocky does not store logs here by default. In order to do this, I installed another service called rsyslog. After properly configuring this service, and then restarting both rsyslog and dhcp-server, I was able to get my logs to show up in the correct location of /var/log/messages.
* Keeping track of what box I'm on. Where both wks01 and my AD machine look so similar, I had a hard time keeping track of what machine I was on. This didn't cause any significant issues, but it is definitely something to watch out for in the future.
***
### New Concepts
* Configuring DHCP! This was completely new to me, but it gave me a good grasp on what DHCP is and how it works. Through configuring the service and viewing packets in Wireshark, I feel like I have a solid foundational understanding of DHCP.
* Rocky OS! I'm also working with it a little bit in SEC-260, but it is proving to be a challenge still. I'm enjoying what I'm learning so far, but still adjusting for sure.
* PuTTy! I'm pretty new to PuTTY, despite the program being on the older side. However, it's very user friendly and works well with ssh connections. It also allows you to save ssh sessions, so that's nice.
### Useful Links
* [DHCP DORA Process](https://www.youtube.com/watch?v=TYhsvGTIFuQ)
* [DHCP RFC](https://www.rfc-editor.org/rfc/rfc2131)
* [rsyslog Documentation](https://www.rsyslog.com/doc/installation/index.html)
* DHCP Links are throughout this tech journal, see Image Sources and DHCPNAK Video for more information