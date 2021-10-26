# Lab 03 - Segmentation

## Goals of the lab
* WKS1: Set-up WKS1 (Win 10 Workstation) on the LAN network
* FW01: Configure NAT and DNS forwarding for the LAN network
* Also, static route for the new MGMT network
* And, update the syslog settings to point to Log01’s new IP
* FW-MGMT: Configure this Vyos Firewall
* It will have 2 interfaces, LAN and the new MGMT (management) Network
* You will need to assign IP addresses to the 2 interfaces, set up default route, NAT, and DNS Forwarding for the MGMT network
* Log01: Move from DMZ to MGMT network
* Web01: Update rsyslog config to point to log01’s new IP address
* MGMT01: Win 2019 Server - set up and configure on MGMT network

## 1. WKS01
Before Starting - check VM Settings and place WKS1 Network Adapter on your LAN Network

Start and Configure WKS01, and please remember your username and password. It’s Windows, so initial boot ups take some moments. 
* If the Champuser account is set up, log in using the normal champuser password
* Create a new account called yourname-adm
* Add your yourname-adm account to the Administrators group
* Change your hostname to wks1-yourname.

**Network settings:**
* IP Address:  172.16.150.50
* Netmask:  255.255.255.0
* Gateway:  172.16.150.2
* DNS:  172.16.150.2

Ensure that when this message pops up after setting network information, select YES.

![image](https://user-images.githubusercontent.com/43732437/138756518-90479eff-4f91-4ec4-ac1a-4ec7df5bab38.png)


## 2. FW01
* Create a new NAT source rule 15 for the LAN. 

* `configure`
* `set nat source 10 description "NAT FROM DMZ TO WAN`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address (ADDRESS)`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`

* Also, don’t forget to forward any DNS request coming from your LAN interface in much the same way you did for your DMZ interface.  Refer to your previous lab for the correct vyOS syntax.

To test the successful completion of the last 2 steps, use these steps:
**From WKS01:**
* show results of the hostname command
* ping the your LAN gateway
* ping champlain.edu
* Be able to access the apache web server that is hosted on web01

## 3. fw-mgmt

The Management Firewall is going to separate the main LAN production network from the systems used by administrators to manage this network.  Your firewall might come with only one interface, so you will need to add another. You will configure them as shown below & delete any other interfaces if any are found.

![image](https://user-images.githubusercontent.com/43732437/138757748-69aeb99e-163f-45b2-9e04-bf6097e044a9.png)


Configure your fw-mgmt firewall's hostname with interface descriptions and interface addresses:
* eth0:  LAN-172.16.150.3/24
* eth1:  MGMT-172.16.200.2/28

Interfaces should look something like this after completion

![image](https://user-images.githubusercontent.com/43732437/138757636-856f6818-ee03-4fbd-b0b1-69368844a971.png)

Set the gateway next-hop and name server to your fw01’s LAN interface address 
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* Set name-server of system: set system name-server (ADDRESS)

## 4. configure fw-mgmt more
 
* Create NAT source rules and DNS forwarding for the MGMT Network.
* Set your fw-mgmt hostname 
* Set your system gateway and name server to 

## 5. Configure Windows Server


