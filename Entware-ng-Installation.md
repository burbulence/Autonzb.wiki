Step 1 install Entware-ng on your NAS, see http://forum.nas-central.org/viewtopic.php?f=249&t=18281
Step 2 Download the Entware-ng zip file from the repository. This contains the script and the config file required. 
Step 3. Unzip the downloaded files and place S80NZBautomator into folder /opt/etc/init.d 
Step 4. Place Autonzb.conf into /opt/etc chmod a+x /opt/etc/init.d/NZBautomator
Step 5. cd /opt/etc/init.d sh -x S80NZBautomator start
Step 6. Post the output to pastebin
step 7. Check the required programs are running

SABnzbd should be running on <your-nas-ip>:8085
nzbget should be running on <your-nas-ip>:6789
Couch should be running on <your-nas-ip>:5050
SickRage should be running on <your-nas-ip>:8081
Headphones should be running on <your-nas-ip>:8181
Mylar should be running on <your-nas-ip>:8090

Config Folders /opt/usr/etc/config
nzbget config folder /opt/share/nzbget (this can be changed to above folder after start up)
SAB SickRage Couchpotato Headphones Mylar data folders /opt/share

Headphones by default only listens on local connections so you have to shut it down and edit the config.ini.
