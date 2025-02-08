**Lab Overview** \
In this lab we configured a Ubuntu 20.04 LTS Server with docker and docker-compose and set up a Wordpress server with docker. To configure Wordpress I used this guide to help: \
https://github.com/docker/awesome-compose/tree/master/wordpress-mysql

**Adding Admin Users** \
Unlike REHL based linux, the ```useradd``` command is not the best to use when creating a new user. Instead use the ```adduser``` command which by default sets up the account a little better. Also instead of "wheel" being the admin group, it is "sudo".

**Configuring Networking with Netplan** \
Netplan configuration files are stored in:
```
/etc/netplan/
```
You can name the configuration file whatever you want as long as it ends with:
```
.yaml
```
My configuration file looks like this: (See the comments for details)
```
network:
    ethernets:
#Specify which network interface to configure (can be found with <ip addr>)
        ens160:
#Disable DHCP
            dhcp4: false
            dhcp6: false
#Set static IP address
            addresses:
                - 10.0.5.16/24
#Set default gateway
            routes:
                - to: default
                    via: 10.0.5.2
#Set custom DNS servers
            nameservers:
                search:
                    - "rose.local"
                addresses:
                    - 10.0.5.5
    version: 2
```
Generate the configuration file:
```
netplan generate
```
Apply the configuration:
```
netplan apply
```
Set the hostname:
```
hostnamectl set-hostname docker01-rose
```
**Install Docker and Docker-Compose**
1. Install docker 
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
```
```
sudo apt install docker-ce
```
```
sudo systemctl status docker
```

2. Install docker-compose
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
```
sudo chmod +x /usr/local/bin/docker-compose
```

**Docker and Docker-Compose Commands** \
Run a docker container:
```
docker run
```
Start docker containers in docker-compose file
```
docker compose up
```
Stop docker containers in docker-compose file
```
docker compose down
```
Note: The docker-compose.yml file can be stored in any directory, just either run your commands from that directory or manually point the command at the directory the file is stored in.