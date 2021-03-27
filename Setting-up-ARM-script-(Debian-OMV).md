
# Auto Install Script For OpenMediaVault/Debian

This is **not recommended** for first time installs. This was only really intended to be used to reinstall on an environment you know works fully with ARM

## For the attended install use:
 ```
 sudo apt install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2_devel/scripts/debian-setup.sh
 sudo chmod +x debian-setup.sh
 sudo ./debian-setup.sh
 ```
 ```reboot``` 
 to complete installation.
 
 
 ## For the silent install use

  ```
 sudo  apt -qqy install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2_devel/scripts/deb-install-quiet.sh
 sudo chmod +x deb-install-quiet.sh
 sudo ./deb-install-quiet.sh
 ```
```reboot``` 
 to complete installation.