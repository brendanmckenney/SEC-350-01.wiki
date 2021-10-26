# SEC350 Assessment Playbook

## **Systems in the environment:**

* rw01.  A WAN based road warrior user running Windows 10.
* edge01.  A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vSphere.
* web01.  A DMZ based CentOS web server.
* syslog01.  A LAN based rsyslog server.
* btv01.  A LAN based Windows 10 workstation.
* srv01.  A LAN based Server 2019 (GUI) management system.

## **Requirement for the assessment:**

* All systems should have an accurate hostname.
* All Linux system should have a sudo user.
* firewalld should only allow essential services and or port/protocols.
* btv01, srv01 should be able to surf the internet.
* btv01, srv01 should be able to navigate to web01.
* web01 should be able to ping and log authentication events and user events to syslog01.
* rw01 should be able to get to web01's custom test page by navigating to edge01's WAN IP address.

## Helpful hints for during the assessment:

* You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on rw01, then start configuring your other servers.
* Make sure to link your firewalls to the appropriate From and To zones.
* Make sure you have a 24 bit netmask 255.255.255.0 on Linux systems.
* --permanent flag on firewall configurations, reload after change.
* Restart any service if you touch a configuration file (network, apache, rsyslog, etc…).
* Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
* Check every VM's network settings to make sure they are on the correct segment.
* Don't forget to look at /var/log/messages to debug firewall issues.
* Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.


## **VYOS Firewall Config**

* Assigning networks and/or adding adapters through vCenter

**Setting the following for the router itself:**

**Hostname**
* `set system host-name <hostname>`

**DNS** 


**Gateway** 
`set system name-server (ADDRESS)`

**IP address/mask on interface**
`set interfaces ethernet eth0 address (ADDRESS)`

**Set description of an interface**
`set interfaces ethernet eth0 description SEC350-WAN`

**DNS Forwarding Rule from one interface to another**
`set service dns forwarding listen-address ADDRESS`
`set service dns forwarding allow-from NETWORK ADDRESS`

**NAT source rules for masquerading**
* configure
* set nat source 10 description "NAT FROM DMZ TO WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address (ADDRESS)
* set nat source rule 10 translation address masquerade
* commit
* save

**Port forwarding (aka Destination NAT)**

**Install “tree” command**
* sudo apt-get install tree

Firewall config:
Create a zone for each interface with default drop and logging:


Create “firewalls” with appropriate rules and link them to the correct zone


# CentOS Config
## **Setting hostname**
`sudo hostname new-hostname`

## **Creating sudo user**
`sudo useradd username` ` sudo usermod -aG wheel username`

## **Network assignment in vCenter**
Assign appropriate adapter settings in vCenter network settings. 

## **Static IP configuration on system**
`nmtui`

## **Httpd service installation and setup**
`sudo yum install httpd` `systemctl`


## **Remove sample pages**
Delete test page at /etc/httpd/conf.d/welcome.conf

## **Create personal index.html page**
Create index.html file in /var/www/html, add content, and restart httpd

## **Configuring host-based firewall**
Allow ports through the firewall: `sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`

Allow a protocol through the firewall: `sudo firewall-cmd --zone=public --add-protocol=http --permanent`

Reload the firewall, which is necessary after adding rules: `sudo firewall-cmd --reload`


# Configure Syslog/Log system and authpriv on other systems

The first step on the Log01 system is to edit the config at /etc/rsyslog.conf

![image](https://user-images.githubusercontent.com/43732437/138793871-a1bda0e1-307a-47b1-af33-88d516d3dc89.png)

![image](https://user-images.githubusercontent.com/43732437/138793871-a1bda0e1-307a-47b1-af33-88d516d3dc89.png)




## 2.
After the config for rsyslog has been edited to match the above, the new file must be made at /etc/rsyslog.d/03-sec350.conf to configure further. This file can be downloaded from the sec350 web server at 10.0.17.3. We can use the command `http://10.0.17.3/sec350/03-sec350.conf. Once the file is downloaded, need to make sure that the file is copied to the /etc/rsyslog.d directory in order for everything to work correctly.

Troubleshooting tips for step 2:

To check if that is an issue - run “ls -Z /etc/rsyslog.d”
The type for the 03-sec350.conf file should be syslog_conf_t
If it is not, you can change with “semanage fcontext -a -t syslog_conf_t /etc/rsyslog.d/03-sec350.conf”
## 3.
Restart the Rsyslog service on log01. sudo systemctl restart rsyslog.service. Send a test log message from Web01 to Log01 by using the command logger -t SEC350 Testing from Web01 to Log01 with Custom Rsyslog Config. Check directory structure using ls -lr --color /var/log/remote-syslog/. Finally, check that the test log message from Web01 to Log01 in the /var/log/remote-syslog/web01-brendan directory.

The following directory structure should be present: 

![image](https://user-images.githubusercontent.com/43732437/138793915-19a14811-5e02-4501-b367-01df76442744.png)


## 4.
Add the authpriv.* line to sec350.conf (in /etc/rsyslog.d) on web01 as shown in the image. Remember to use your IP address for log01.

![image](https://user-images.githubusercontent.com/43732437/138793997-7f685680-4128-462c-bd5b-c99749f397b6.png)

## 5.
rw01 --> Web01
SSH into web01 from rw01, and type the password incorrectly one or twice to trigger an authentication log event. Check /var/log/remote-syslog/web01-brendan/ and find the wrong password login events for sshd within Log01.

## 6.
fw01 authpriv configuration

![image](https://user-images.githubusercontent.com/43732437/138794057-e08d4b8f-34af-4bc9-8034-ff268d132300.png)

(Enter IP address in the first command for Log01.) Install the tree package using yum on Log01 with `sudo yum install tree`

7.
Install Splunk on Log01
Copy over splunk to log01 using:

![image](https://user-images.githubusercontent.com/43732437/138794087-e93f7237-70b6-4f3e-88ad-7f4cb00dfc37.png)

Then install on log01:

![image](https://user-images.githubusercontent.com/43732437/138794114-25fe3732-4103-4c9c-91da-55a00f705daa.png)


Then start splunk:

`cd /opt/splunk/bin` `./splunk start --accept-license`

💣 Do not forget your Splunk Admin Password!

`./splunk enable boot-start`

8.
Configure Log01 Firewall to allow Splunk and add data to Splunk

Allow port 8000/tcp through the firewall on Log01
Settings → Data Inputs → Files and Directories → New Local File and Directory on splunk Use the following settings:
Continuously Monitor and Next
See screenshot below to help with next page
Select a source type of of Operating System->linux_messages_syslog
Select segment 4 of the log path to be the host name example: /var/log/remote-syslog/hostname.
Create a new index called remote-syslog (accept defaults for the new index)

![image](https://user-images.githubusercontent.com/43732437/138794157-108146e4-a3e0-478e-9a0a-1d30f924bbc6.png)


Open the new data sure in search if prompted to.
9.
Generate auth events

![image](https://user-images.githubusercontent.com/43732437/138794173-f8776606-fb92-4acb-98c3-44170c31e26b.png)





