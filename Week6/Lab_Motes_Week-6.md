**WEEK 6: NETWORK CONFIGURATION AND MANAGEMENT**



Subject: IT 123 – System Administration and Maintenance  

Course, Year \& Section: BSIT-4A  

Students: Franco B. Marcelo | Angela R. Barajas  

Professor: Guillermo V. Red, Jr.









**PART 1: CHECK CURRENT DHCP CONFIGURATION**



We first checked the current network configuration of the Ubuntu Server using basic CLI commands.



============================

|| **Commands Used**    

||                                  

||  ip a                          

||  ip route                    

||  cat /etc/resolv.conf  

==========================



The **ip a** command was used to display the active network interfaces and assigned IP addresses.



The **ip route** command was used to identify the default gateway and routing information.



The **/etc/resolv.conf** file was checked to view the current DNS configuration.



The initial configuration used DHCP through the VirtualBox network.











**PART 2: CONFIGURE STATIC IP**



The Netplan configuration file was edited to manually configure the network interface.



===============================================

Configuration File

&#x09;sudo nano /etc/netplan/00-installer-config.yaml



Server A Configuration

&#x09;IP Address: 192.168.1.150/24

&#x09;Gateway: 192.168.1.1

&#x09;DNS: 8.8.8.8



Apply Configuration

&#x09;sudo netplan apply



Verification

&#x09;ip a

&#x09;ip route

===============================================





The **ip a** command was used to verify the assigned static IP, while ip route was used to verify the routing configuration.













**PART 3: RETURN TO DHCP**

The Netplan configuration was modified to switch the network interface back to DHCP.





==========================

Configuration

&#x09;network:

&#x09;  version: 2

&#x09;  ethernets:

&#x09;    enp0s3:

&#x09;      dhcp4: true



Apply Configuration

&#x09;sudo netplan apply



Verification

&#x09;ip a

===========================



The ip a command was used to verify that the interface received an IP address dynamically from the DHCP server.













**PART 4: CLI TROUBLESHOOTING**



Several CLI networking tools were used to test and troubleshoot network connectivity.



1\. Ping

ping -c 4 192.168.1.1



Used to test connectivity with the network gateway.



2\. Traceroute

sudo apt install traceroute -y

traceroute google.com



Used to display the path taken by packets toward google.com.



3\. NSLookup

nslookup google.com



Used to test DNS resolution and verify that google.com could be resolved.



4\. SS

ss -tuln



Used to display active listening TCP and UDP sockets.











**PART 5: OPTIONAL WINDOWS SERVER EXERCISE**



This part was optional and was not required for our Ubuntu Server implementation.









**PART 6: STUDENT EXERCISE**

Scenario: One Ubuntu server must use a static IP for internal services, while another server must remain on DHCP.





**TASK 1: SERVER A – STATIC IP**



===========================



Server A was configured with:



IP Address: 192.168.1.150/24

Gateway: 192.168.1.1

DNS: 8.8.8.8



Apply Configuration

sudo netplan apply



Verify

ip a

ip route

===========================





The commands confirmed the static IP address and routing configuration.







**TASK 2: SERVER B – DHCP**



Server B was configured to obtain its IP address automatically through DHCP.



===============================

Verify IP Address

ip -4 addr show enp0s3



Verify Route

ip route



Server B received:



192.168.1.4/24

==============================







**TASK 3: VERIFICATION**

Cross-Ping: Server A → Server B



=============================

From Server A:



ping -c 4 192.168.1.4

Cross-Ping: Server B → Server A

=============================







=========================

From Server B:



ping -c 4 192.168.1.150

=========================







======================

Internet Connectivity

ping -c 4 google.com



DNS Verification

nslookup google.com



Route Verification

traceroute google.com

======================







The cross-ping tests were used to verify communication between Server A and Server B, while ping, nslookup, and traceroute were used to verify Internet connectivity, DNS resolution, and network routing.

