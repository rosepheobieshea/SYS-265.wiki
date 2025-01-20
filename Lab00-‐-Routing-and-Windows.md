**Intro and Pre-reqs**
- This lab is pretty straight forward as long as you keep track of your IP addresses and make sure to assign the right networks to the VMs before booting everything up. We're gonna be setting up a pfSense router (fw01-rose), AD on a Windows Core server (yuck) (ad01-rose), a management server with Windows Server 2019 (mgmt01-rose), and a workstation (wks01-rose).

**pfSense Configuration**
- This is pretty straightforward, just make sure to double check the MAC addresses of the NICs in vSphere and in pfSense to make sure you're routing the WAN and LAN interfaces to the correct place. 
1. Select "1" from the menu to assign the WAN and LAN interfaces. Select no for VLAN setup, then enter the interfaces for WAN and LAN respectively. 
2. Select "2" from the menu to assign WAN and LAN IP addresses. Select the appropriate interface and assign the appropriate options. In this case for the WAN interface use your assigned IP address and upstream gateway address. Disable IPv6 networking and disable web console communication over HTTP.

**wks01 Initial Configuration and pfSense Final Touches**
- Most of the configuration done in this step for wks01 will be overwritten, we just need it in a good enough place to access the pfSense web-configurator.
1. Set the hostname to "wks01-rose" and then reboot.
2. Next open up lusrmgr.msc and create a new local administrator account.
3. Now assign the following network settings: \
IP Address: 10.0.5.100 \
Subnet: 255.255.255.0 \
Gateway and DNS: 10.0.5.2 
4. Now type in 10.0.5.2 into the web browser to access the pfSense web configurator. Login with the username "pfsense" and the password "admin". Set the following options: \
Hostname: fw01-rose \
Domain: rose.local \
Primary DNS server: 8.8.8.8 \
Make sure to unblock RFC1918 and then change the password.

**ad01 Initial Config**
- Before installing AD services we need to do some initial setting up, so open up sconfig.
1. Enter the following network settings: \
IP: 10.0.5.5 \
Subnet: 255.255.255.0 \
Gateway: 10.0.5.2 \
Preferred DNS: 10.0.5.2 
2. Set the hostname to "ad01-rose" and then make sure that automatic updating is off and the time is congruent with the rest of your enviroment. Reboot.
3. Now invoke powershell by typing: \
`powershell` \
Install AD with: \
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` \
Once this completes, install the Forest with: \
`Install-ADDSForest -DomainName rose.local` 
4. Once install has completed and the server has rebooted you should now be logged in as the domain administrator account.

**mgmt01 Config**
- mgmt will be the management server which will provide a GUI to configure AD and DNS services on the Windows Core Server.
1. Enter the following network settings: \
IP: 10.0.5.10 \
Gateway: 10.0.5.2 \
DNS: 10.0.5.5 
2. Set the hostname to mgmt01-rose, and then join to the rose.local domain. Use the local AD admin credentials to login, username: administrator.
3. After reboot, login as the AD administrator.
4. Now we need to install Remote Server Administration Tools (RSAT) on the management server. To do this go to "Add Roles and Features" wizard and select the management server. Check the following options in the "Features" tab: 
![image](https://github.com/user-attachments/assets/6c3002ae-740e-411d-9b98-9fffe30abf69)
5. Once the install finishes, we need to add the AD server to Server Manager. Go to Manage> Add Servers, then click "Find Now". ad01-rose should show up in the resutls, select it and then add it to the selected field.
6. Once ad01 is added, it will likely give an authentication error. To rectify this we need to give the management server the login credentials for the ad01 server. To do this go to All Servers, then right click on ad01 and select "Manage As ...". Enter the credentials for the local AD admin account. Refresh and the server should now be available. 

**Adding Domain Users and DNS Records**
- Now we need to add named privileged and unprivileged AD accounts and DNS records for the device on the network.
- First we will create our AD accounts
1. Go to the AD DS tab in server manager, right click on the AD server and select "Active Directory Users and Computers". Once you're in the manager open up the AD and navigate to the Users folder, then right click and select New> User. 
2. Assign the appropriate name and logon name for the user. For me that would be rose.local and rose.local-adm respectively.
3. To elevate the admin account to administrator privileges right click on the user you just created, click on "Properties" and then "Member Of". Click "Add..." and type in "Domain Admins" in the text box. 
- Now to set up DNS
1. Go to the DNS tab in server manager, right click on the AD server and select "DNS Manager". Right click on "Reverse Lookup Zones" and select "New Zone". Continue with default values and enter the network ID: 10.0.5. Continue with defaults and close the installer. 
2. Now, open up the forward lookup zones folder under your domain folder. Right click and select "New Host (A or AAAA)...". Enter the appropriate hostname and IP address and make sure to click "Create associated pointer (PTR) record".

**wks01 Final Config**
- Now that we have AD set up, we can join our workstation to the domain.
1. Change the DNS server address to that of the AD server (10.0.5.5).
2. Join the rose.local domain and use your newly created named admin AD user to authorize the action.