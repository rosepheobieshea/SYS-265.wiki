**Prerequisites** \
This guide assumes you have already completed the docker lab and have a working installation of docker and docker compose. Throughout this guide make sure to use ```docker compose <command>``` instead of ```docker-compose <command>``` as ```docker-compose``` utilizes the v1 syntax and will cause errors. 
1. Allow ports 8080, 8989, 7878, 9117, 5055, and 32400 through the firewall with: ```sudo ufw allow <port>```. Don't forget to reload the firewall after!
2. We will be running Plex outside of a docker container for compatibility's sake. Install it with the following commands:
```
echo deb https://downloads.plex.tv/repo/deb public main | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
```
```
curl https://downloads.plex.tv/plex-keys/PlexSign.key | sudo apt-key add -
```
```
sudo apt update
```
```
sudo apt install plexmediaserver
```
Check that the service is running:
```
sudo systemctl status plexmediaserver
```
3. To configure Plex open a web browser on wks01 and enter ```docker01-rose:32400/web```. Sign in with your account and continue with default values. Go to Settings>Manage>Libraries to add libraries, set the path for Movies and TV shows to ```/mnt/plex```.
![image](https://github.com/user-attachments/assets/78ca729e-8684-45f2-99a8-711ca2303cc2)

**Setting up the config file**
Where you put the config file doesn't really matter, I like to create a docker directory in my home directory. If you haven't already, create a file called ```docker-compose.yml```. Paste the following into it:
```
version: "3"
services:
    qbittorrent:
        restart: unless-stopped
        privileged: true
        volumes:
            - /opt/docker/qBittorrent/config/:/config
            - /mnt/plex/:/data
        environment:
            - PUID=0
            - PGID=0
            - TZ=US/Eastern
            - VPN_ENABLED=yes
            - VPN_TYPE=wireguard
            - LAN_NETWORK=10.0.5.0/24
            - ENABLE_SSL=no
            - HEALTH_CHECK_HOST=one.one.one.one
        ports:
            - 8080:8080
        image: dyonr/qbittorrentvpn
    sonarr:
        image: lscr.io/linuxserver/sonarr:latest
        container_name: sonarr
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
        volumes:
            - /opt/pvr/sonarr:/config
            - /mnt/plex:/data
        ports:
            - 8989:8989
        restart: unless-stopped
    radarr:
        image: lscr.io/linuxserver/radarr:latest
        container_name: radarr
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
        volumes:
            - /opt/pvr/radarr:/config
            - /mnt/plex:/data
        ports:
            - 7878:7878
        restart: unless-stopped
    jackett:
        image: lscr.io/linuxserver/jackett:latest
        container_name: jackett
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
            - AUTO_UPDATE=true
        volumes:
            - /opt/pvr/jackett:/config
            - /mnt/plex/downloads:/downloads
        ports:
            - 9117:9117
        restart: unless-stopped
    overseerr:
        image: lscr.io/linuxserver/overseerr:latest
        container_name: overseerr
        environment:
            - PUID=1000
            - PGID=1000
            - TZ=Etc/UTC
        volumes:
            - /opt/pvr/overseerr:/config
        ports:
            - 5055:5055
        restart: unless-stopped
```
Now that our config file is in order, you should be able to start the containers with: ```docker compose up```.

**qBittorrent Configuration** \
Now we will configure the qBittorrent client and set up the application to use a VPN for communication. This will keep our traffic private and prevent our ISP from sending us DMCA notices. Because every VPN provider does this differently I won’t provide specific instructions on how to obtain a Wireguard configuration file. Once you have obtained a configuration file you can follow these instructions. 
1. Name your configuration file ```wg0.conf``` and place it in: ```/opt/docker/qBittorrent/config/wireguard/```. Reload the containers by running ```docker compose down```, then ```docker compose up```.
2. Login to qBittorrent's web ui from wks01 with the address ```docker01-rose:8080```. The default login username is "admin", and the password is "adminadmin". Make sure to change these once you login.
3. Go to Settings>Downloads and change the default save path to ```/data```. Scroll down and click save. 
![image](https://github.com/user-attachments/assets/ddcf2e60-4d1d-42fc-9720-f47117591fa5)

**Configure Sonarr** \
Now we will configure Sonarr to talk to our torrenting client and the file system. 
1. Enter docker01-rose:8989 to load up Sonarr’s web console. Select Forms under the Authentication Method section and set a username and password.
2. Go to Settings>Download Clients and click the plus icon. Scroll down and select qBittorrent. 
3. Enter the following values: \
Name: qBittorrent \
Host: qbittorrent \
Username: [your username for the qBittorrent Web UI] \
Password: [your password for the qBittorrent Web UI] \
You can leave everything else as default. Click the Test button to make sure everything works, then click Save. \
![image](https://github.com/user-attachments/assets/ac516d41-cadd-4760-a56e-ac9b4720c5ea)
4. From the command line run the following command:
```
sudo chmod -R 777 /mnt/plex
```
5. Go to Settings>Media Management and scroll down to the Root Folders section. Click "Add Root Folder" and enter ```/data/``` as the path. \
![image](https://github.com/user-attachments/assets/4a17f02d-c194-405a-80df-7169257380e9)

**Configuring Radarr** \
Configuring Radarr is exactly the same process as configuring Sonarr, so follow the same procedure. To access Radarr’s management console enter docker01-rose:7878 in the browser.

**Configuring Jackett** \
To access Jackett's configuration page, enter docker01-rose:9117 into the web browser.
1. Scroll down and set an admin password. 
2. Scroll to the top of the page and click "Add Indexer". For our testing purposes we’ll be using 1337x, but you can add any and as many indexers as you want. Once you have selected an indexer, press the green plus button on the far right to add the indexer.
3. Once you add an indexer to Jackett, you will then need to add that indexer to Sonarr and Radarr. These instructions will be based on Radarr, but should be identical for Sonarr as well. For Indexers like 1337x that provide movies and Tv shows it is a good idea to add it to both Radarr and Sonarr.
4. In Radarr go to Settings>Indexers and then press the plus icon. Scroll down and select the Torznab option.
![image](https://github.com/user-attachments/assets/84c1c735-9c84-46c0-9051-9547e265dd3c) \
In Jacakett, click the Copy Torznab Feed next to the indexer of your choice. Paste this into the URL field in Radarr. Do the same for Jackett's API key. \
![image](https://github.com/user-attachments/assets/d26b3351-00ce-428a-9fa5-f5fd2b0c61d6)
![image](https://github.com/user-attachments/assets/e28e2641-96ee-4bd4-b6a5-3ce1143eed28)
![image](https://github.com/user-attachments/assets/757dbe4d-9ab5-4756-b312-9efcb150cc5b)
5. Repeat this process for adding indexers to Sonarr 

**Configuring Overseerr** \
To access Jackett's configuration page, enter docker01-rose:5055 into the web browser.
1. First, sign in with your Plex account.
2. Once you login you’ll be taken to the Plex Settings page. Click the refresh button to scan for available servers. Make sure to select an address with the [local] tag. 
![image](https://github.com/user-attachments/assets/ee617c65-6f08-4fbd-86e0-052d16e632ff)
3. Press the Sync Libraries button and the select the libraries you want to add to Overseerr. I’m going to add my Movies and TV library. Once you are done adding libraries click the Continue button.
![image](https://github.com/user-attachments/assets/ccb4cea7-8343-41d8-b02e-41bb61b98527)
4. Now that we’ve configured our Plex server, we need to add the Radarr and Sonarr Services. Again the process will be identical for Radarr and Sonarr so I will only be showing Radarr. 
![image](https://github.com/user-attachments/assets/8171af99-401a-4f45-90af-37a190a0dcec)
5. Once you click the add button you will be taken to this page. Check the Default Server button, then name the server either Radarr or Sonarr dependingon which service it is. For hostname, enter either radarr or sonarr. Leave the port as default. 
![image](https://github.com/user-attachments/assets/993c6484-c335-414e-8f5f-837d3fae7d45)
6. Now we need to retrieve our API key. To do this go to Radarr. In Radarr go to Settings>General and scroll down to the API Key section. Copy the key and paste it into Overseerr and click the Test button to establish the connection.
7. Once a connection has been established with Radarr we can select the Quality profile and root folder. For Quality Profile, choose the Any option. Set the root folder as /data.. Make sure to check the Enable Scan Option and then click Add Server. \
![image](https://github.com/user-attachments/assets/a7db6cdb-7cc4-4222-8b6e-e4a77518dfb1)
8. Repeat this same process for Sonarr, replacing the names where appropriate. Sonarr may require a language profile select, the Depreciated option should work fine. 





