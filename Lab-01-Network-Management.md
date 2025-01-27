**Overview**
This lab wasn't too bad to complete, it mostly consisted of installing/enabling snmp services on several different operating systems (freeBSD, Windows, and REHL Linux). The biggest issue I had with this lab was on of my Linux boxes randomly disconnecting from the network, still no clue why. 

**Enabling SNMP on pfSense**
1. Go to the pfSense web configurator. From the dashboard select Services>SNMP
2. Make sure to check "Enable the SNMP Daemon...". Enter anything friendly for the System Location and System Contact values. For the Community String box, enter whatever you want as well, but remember everything else you're going to be monitoring with SNMP will need to use the same string.
3. Also make sure to bind the service to the LAN interface, we don't want pfSense broadcasting SNMP data out to the open internet.
4. Click save to restart or enable the daemon.

**Installing and Enabling SNMP on RHEL Linux**
- Here, the SNMP service works similarly to a web server, except instead of a website our server is handing out system information.
1. Install SNMP
```
sudo dnf install net-snmp-utils net-snmp -y
```
2. Cd to /etc/snmp/snmpd.conf. Make a backup copy of the original config file and replace the contents of the original config file with the following:
```
com2sec myNetwork 10.0.5.0/24 SYS265
group my ROGroup v2c myNetwork
view all included .1 80
access my ROGroup "" any noauth exact all none none
```
3. Enable the snmpd service and check that it is running.
4. Allow port 161/udp through the firewall.

**Installing SNMP on Windows Servers**
- This process can be used for either remotely managed Windows servers, or the local server itself.
1. Open up server manager and go to Add Roles and Features. In Server Selection select the appropriate server and then go to the Features tab. Scroll down and select "SNMP Service".

**Enabling Remote Management on Remote Windows Servers**
- By default, Windows firewall blocks remote management from Server Manager.
1. Invoke a remote Powershell session with the desired machine (in this case ad01).
```
Enter-PSSession ad01-rose
```
2. Allow the service through the firewall.
```
Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
```
3. Now that we can access the Remote Management console go to the All Servers tab in Server Manager, right click on the desired server, and then select Computer Management. Double click on Services and Applications, then click on Services, right click on SNMP Services and select Properties. 
4. In the Security tab add a community with the same name as you set for pfSense and all your other machines (in this case SYS265), make sure it is set as read only. Then edit the value under "Accept SNMP packets from these hosts", and change it to nmon01-rose. Save and exit the menu.
5. Right click on the service and restart it. 