
# Auto Install Script For OpenMediaVault/Debian

This is **not recommended** for first time installs. This was only really intended to be used to reinstall on an environment you know works fully with ARM

## For the attended install use:
 ```
 sudo apt install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2_devel/scripts/debian-setup.sh
 sudo chmod +x debian-setup.sh
 sudo ./debian-setup.sh
 sudo chmod +x /opt/arm/scripts/update_key.sh
 ```
 ```reboot``` 
 to complete installation.
 
 
 ## For the silent install use

  ```
 sudo  apt -qqy install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2_devel/scripts/deb-install-quiet.sh
 sudo chmod +x deb-install-quiet.sh
 sudo ./deb-install-quiet.sh
 sudo chmod +x /opt/arm/scripts/update_key.sh
 ```
```reboot``` 
 to complete installation.



## Post install (both versions)

### Setting up the database
You will need to visit your http://WEBSERVER_IP:WEBSERVER_PORT/setup  
							&#x26A0; &#x26A0; **!!!WARNING!!!** &#x26A0; &#x26A0;  					

Visiting this page will delete your current database and create a new db file. You WILL lose jobs/tracks/etc from your database
This will setup the new database, and ask you to make an admin account. Because of the changes to the armui its not possible to view/change/delete entries without logging in. 
Due to these large number of changes to the database its not currently possible to upgrade without creating a new database, this may change later
but for now you will lose all previous jobs/tracks/configs.

Once it has deleted the current database, it will redirect you to create an admin account. You must create an admin account to interact with the new ARMui.

Alternatively you can insert a disc or trigger it manually by running 
`/usr/bin/python3 /opt/arm/arm/ripper/main.py -d sr0 | at now` in a terminal/ssh

### File Permissions 

Make sure arm has write permission to the folder you have selected in the arm.yaml. If you haven't changed the arm.yaml it will be `/home/arm`

For example `sudo chmod -R 777 /home/arm` **Please check/change these, this is for example only!**