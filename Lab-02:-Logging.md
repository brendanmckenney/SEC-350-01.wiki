# Lab 02: Logging

In this Lab, we are configuring logging within the vcenter environment. 

## 1. 
The first step on the Log01 system is to edit the config at **/etc/rsyslog.conf**


![image](https://user-images.githubusercontent.com/43732437/138751488-71837515-d4bd-404a-91ed-1ac77b4e222f.png)

![image](https://user-images.githubusercontent.com/43732437/138751550-ff04942e-e397-4297-a51a-3464cb6ba8ef.png)


## 2. 
After the config for rsyslog has been edited to match the above, the new file must be made at **/etc/rsyslog.d/03-sec350.conf** to configure further. This file can be downloaded from the sec350 web server at **10.0.17.3**. We can use the command `http://10.0.17.3/sec350/03-sec350.conf. Once the file is downloaded, need to make sure that the file is copied to the /etc/rsyslog.d directory in order for everything to work correctly. 

**Troubleshooting tips for step 2:**
* To check if that is an issue - run “ls -Z /etc/rsyslog.d”
* The type for the 03-sec350.conf file should  be syslog_conf_t
* If it is not, you can change with “semanage fcontext -a -t syslog_conf_t /etc/rsyslog.d/03-sec350.conf”

## 3. 
Restart the Rsyslog service on log01. `sudo systemctl restart rsyslog.service`. Send a test log message from Web01 to Log01 by using the command `logger -t SEC350 Testing from Web01 to Log01 with Custom Rsyslog Config`. Check directory structure using `ls -lr --color /var/log/remote-syslog/`. Finally, check that the test log message from Web01 to Log01 in the `/var/log/remote-syslog/web01-brendan` directory.

The following directory structure should be present:
![image](https://user-images.githubusercontent.com/43732437/138753571-7b43cfbc-016d-4a08-b28c-7d747411781b.png)

## 4. 
Add the authpriv.* line to sec350.conf (in /etc/rsyslog.d) on web01 as shown in the image. Remember to use your IP address for log01.

![image](https://user-images.githubusercontent.com/43732437/138754120-c9d3c6df-0d1b-4b02-a125-d329197bc6bc.png)

## 5. 
### rw01 --> Web01

SSH into web01 from rw01, and type the password incorrectly one or twice to trigger an authentication log event.
Check /var/log/remote-syslog/web01-brendan/ and find the wrong password login events for sshd within Log01.

## 6.
### fw01 authpriv configuration

![image](https://user-images.githubusercontent.com/43732437/138754658-c2c1d661-f431-4cf0-90a5-3f7d92ce3243.png)

(Enter IP address in the first command for Log01.)
Install the tree package using yum on Log01 with `sudo yum install tree`


## 7.
### Install Splunk on Log01
Copy over splunk to log01 using:

![image](https://user-images.githubusercontent.com/43732437/138755076-7c5b84cc-58cf-49a8-bc8a-834beb4337ed.png)

Then install on log01:

![image](https://user-images.githubusercontent.com/43732437/138755123-8f9a823d-264d-4f9a-9a7f-a987dbcb2a13.png)

Then start splunk:

`cd /opt/splunk/bin`
`./splunk start --accept-license`

💣 **Do not forget your Splunk Admin Password!**

`./splunk enable boot-start`


## 8.
Configure Log01 Firewall to allow Splunk and add data to Splunk

* Allow port 8000/tcp through the firewall on Log01
* ****Settings → Data Inputs → Files and Directories → New Local File and Directory**** on splunk
Use the following settings:
* Continuously Monitor and Next
* See screenshot below to help with next page
* Select a source type of of Operating System->linux_messages_syslog 
* Select segment 4 of the log path to be the host name example:  /var/log/remote-syslog/hostname.
* Create a new index called remote-syslog (accept defaults for the new index)

![image](https://user-images.githubusercontent.com/43732437/138755696-9c0ffd59-b319-4f12-ab01-b6c8ff4b59ee.png)

* Open the new data sure in search if prompted to. 

## 9.
### Generate auth events
![image](https://user-images.githubusercontent.com/43732437/138755968-1a6001a5-de06-4747-9681-dd5c5fe03b54.png)













