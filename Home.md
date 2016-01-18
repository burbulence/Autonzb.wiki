Welcome to the NSA-Autonzb wiki!

How To Install SickBeard Couchpotato and SABnzbd on a zyxel NSA 325(and possibly other Zyxel NAS drives)

YOU MUST REINSTALL FFP IF UPGRADING TO V0.98 OF THE SCRIPT

I have only tested this on an NSA325 so cannot confirm it will work on anything other than a 325. Others have confirmed it works on a 325v2, 320, and 310

This is my first attempt at script writing and I take no responsibility for any data loss etc running this script may cause

Setting up the NAS from factory defaults:
Remove FFP from the web interface under packages, remove all preferences/settings when prompted -- There is no other way!!!

1) Install Fonz Fun Plug 0.7 

Either install and run from a USB stick following these instructions http://zyxel.nas-central.org/wiki/FFP-stick
Or Install as a Zypkg following these instructionshttp://zyxel.nas-central.org/wiki/FFP_as_zypkg
Or checkout Mijzelf's metarepository install - probably the easiest http://forum.nas-central.org/viewtopic.php?f=249&t=14553

All have their advantages, running from USB leaves the filesystem on the NAS pretty much as stock, but if you are using it as a long term solution i prefer to install from the repo, 

2) Install uwsiteloader - Open terminal or Putty and run the following commands.

ssh root@nas.ip.address
enter your root (admin) password

wget http://wolf-u.li/u/441 -O /ffp/bin/uwsiteloader.sh
   chmod a+x /ffp/bin/uwsiteloader.sh
   uwsiteloader.sh


select all sites using the up/down arrows and spacebar select OK and hit enter to update.

3) In terminal or Putty

slacker -Uui br2:python
choose the following "python 2.7.5, pip-1.5.4 and setuptools-3.4.4"

4) Run each of these and install the packages, if they do not show in list they are already installed
Code:
slacker -ui s:bzip2 s:zlib br2:expat s:gcc-solibs uli:gdbm-1.10 br2:gettext br2:libiconv br2:libffi br2:ncurses s:openssl br2:readline mz:sqlite-3.7.10

Code:
slacker -ui s:autoconf s:automake s:binutils s:bison s:flex br2:intltool s:gcc s:gmp s:linux-headers s:make-3.81 s:mpfr s:pkg-config s:uClibc

Code:
slacker -ui br2:curl memiks:par memiks:par2cmdline  memiks:unrar memiks:git s:mpc s:libxml2 uli:libxslt s:libgpg-error s:libgcrypt br2:rtmpdump


5)Then run this command, it will take a while to complete and sometimes look like it has frozen, leave it grab a coffee/beer whatever.
Code:
pip install cheetah feedparser pyOpenSSL pysqlite cryptography==0.6 lxml

It should finish with the following message
Quote:
Successfully installed cheetah feedparser pyOpenSSL pysqlite Markdown cryptography six cffi pycparser lxml

make sure above line is the same as your output.

use the cryptography==0.6 as the later version has a bug.

6) Download V0.98 from the main repo

V0.9x has had some major changes to previous releases, it now calls a config file which contains the file structure setup information. it also contains user adjustable settings to give you the option of installing or skipping certain programs (See section 7).


Give the script a name, for example autonzb.sh, and save it to /ffp/start (use filezilla or your favourite sftp client, it is easiest to copy files to the NAS) make sure it is saved as plain text, no formatting etc.

7) Open config.cfg with a text editor and set Sabnzbd CouchPotato Sickbeard Headphones Mylar and Nzbtomedia to either 1 for Install or 0 for skipped. 

(I have left bindmount in the config file as it is needed for those running 0.95, anyone running 0.98 should disregard it) 

Also save it to /ffp/start

8) Back in Terminal type:
Code:
cd /ffp/start
sh yourscriptname.sh (replacing yourscriptname with the actual name of the script)

It should now be configuring your folder locations needed for the installation of SABnzbd CouchPotato and SickBeard, installing the program data and starting them.
Type
Code:
chmod a+x yourscriptname.sh

This will run the script during startup of the NAS

9) after the script has completed open your web browser and browse to:

Your.NAS.IP:8081 (For Sickbeard)
Your.NAS.IP:5050 (For CouchPotato)
Your.NAS.IP:8085 (For SABnzbd)
Your.NAS.IP:8181 (For Headphones)
Your.NAS.IP:8090 (For Mylar)

SABnzbd and CouchPotato should open in wizard mode, complete the setup to your preferences.
SickBeard Headphones and Mylar will start to a blank database again to configure to you preferences.
All preferences will be saved to /i-data/md0/admin/configuration/...

10) The script will check for updates each time it is run, and if available, download and install them. it will also run the programs on each startup. I have set the script to run each time the NAS starts up on my NAS, i suggest doing the same:

add all your settings to autoProcessMedia.cfg ie

[SickBeard]
sbCategory = tv
host = localhost
port = 7071
username = 
password = 
web_root = 
ssl = 0
delay = 0
watch_dir = 
fork = auto
delete_failed = 0

see the wiki for more info on setup for postprocessing script and failed download handling Here