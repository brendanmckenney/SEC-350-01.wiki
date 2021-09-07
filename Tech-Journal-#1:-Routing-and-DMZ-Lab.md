# #1: Routing and DMZ Lab
8/31/21

# LINUX CONFIG

For Linux systems:
- Setting hostnames in Linux
- Creating sudo users in Linux
- Assigning static IPs in Linux
- Updating firewall in Linux
- Setting up httpd/Apache
- Setting up rsyslog

## **Setting hostnames in linux**
For this lab, we setup one Ubuntu w/ GUI machine and 2 CentOS 7 machines.
For the CentOS machines, to change the static hostname we must edit a config file. The file is located at: /etc/hostname.

For the Ubuntu GUI machine, we can simply use the _hostname_ command, like so:
`sudo hostname new-hostname`

##  Creating sudo users (CentOS and Ubuntu)
(CentOS) To create a new user and add the new user to the sudo (wheel) group, use the following commands:
- Create new user: `sudo useradd username`
- Add user to wheel (sudo) group: `sudo usermod -aG wheel username`

To create a new sudo user in Ubuntu, we can do so using the GUI.
- Navigate to settings > Select Users and Groups > Add New User > Authenticate > Fill In information about new user > Change account type to Admin

## Assigning Static IPs in Linux
To assign a static IP to a **CentOS ** machine, we can use the `nmtui` command. 
This will start the nmtui program that can be used to configure the machines networking information. 
- First, select "Edit a connection". Next, select the ethernet adapter you with to configure, you will most likely only have one. 
- Scroll down to IPv4 Configuration and fill out the information appropriately. Make sure that "Automatically Connect" is checked at the bottom. 
- Back out of the menu and restart the network.

To assign networking information to an **Ubuntu** GUI machine, do the following. 
- Navigate to the top right and find the network icon. Click on it, and select "Edit Connections"
- Double click on your connection. Then, select IPv4 Settings from the top bar. Click "Add" and fill in the networking information. 
- Finally, make sure to click save at the bottom right of the window. 
- One final step that can be taken is to restart the network service from the command line to ensure the new settings take hold:
 `sudo service network-manager restart`

## Updating Firewall rules in Linux
To change the firewall rules in Linux, we can use a combination of the following commands.
- To allow ports through the firewall permanently: `sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`
- To allow a protocol through the firewall: `sudo firewall-cmd --zone=public --add-protocol=http --permanent`
- To reload the firewall, which we will want to do after adding rules: `sudo firewall-cmd --reload`

To add ports with UFW (Ubuntu).
- To allow ports through the firewall: `sudo ufw allow 80/tcp`
- To allow protocols through the firewall: `sudo ufw allow ssh`
- To reload the firewall: `sudo ufw reload`

## Configuring HTTPD on CentOS 7
The following will describe how to install and properly enable HTTPD (Apache).
- Download the HTTPD package using the following command: `sudo yum install httpd`
- Confirm it's status by using: `sudo systemctl status httpd`
- If HTTPD is not started, we can start it using `sudo systemctl start httpd`
- Lastly, we need to confirm that HTTP traffic is allowed and ports 80 and 443 are open in order for other systems to be able to connect to the Apache Server. We can use the firewall instruction above to enable these. 

## Enable Rsyslog on CentOS
The following will describe how to enable Rsyslog on CentOS systems.
- First, we need to allow the ports and protocols through the firewall that Rsyslog uses. 
- We will need to enable the UDP protocol and port 514 (TCP and UDP).
- Then, uncomment `$ModLoad` and `$UDPServerRun` under Provides UDP syslog reception and `$ModLoad` and `InputTCPServerRun` under Provides TCP Syslog Reception within the /etc/rsyslog.conf file.
- Check that Rsyslog is listening: `sudo netstat -tupan | grep 514`


# VYOS
- Configuring interfaces
- NAT
- DNS Forwarding

## Configure network interfaces
To use any of the following commands, VYOS must be in configure mode, which we can access by using `configure`.
All config commands must be followed by `commit` and `save` in order for the changes to set properly.
The following will show how to configure network interfaces within VYOS.
- To edit interface address: `set interfaces ethernet eth0 address (ADDRESS)`
- To delete an interface address: `delete interfaces eth0 address (ADDRESS)` 
- To set the description of an interface: `set interfaces ethernet eth0 description SEC350-WAN`

To set a route:
- `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
- Set name-server of system: `set system name-server (ADDRESS)`

To set DNS Forwarding: (Example commands from lab)
- `configure`
- `set nat source 10 description "NAT FROM DMZ TO WAN`
- `set nat source rule 10 outbound-interface eth0`
- `set nat source rule 10 source address (ADDRESS)`
- `set nat source rule 10 translation address masquerade`
- `commit`
- `save`










