
# Auto Install Script For Ubuntu 20.04

This is **not recommended** for first time installs. This was only really intended to be used to reinstall on an environment you know works fully with ARM. (Dev environments etc)

## For the attended install use:
 ```
 sudo apt install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2.4_dev/scripts/ubuntu-20.04-install.sh 
 sudo chmod +x ubuntu-20.04-install.sh 
 sudo ./ubuntu-20.04-install.sh 
 ```
 ```reboot``` 
 to complete installation.
 
 
 ## For the silent install use

  ```
 sudo  apt -qqy install wget
 wget https://raw.githubusercontent.com/1337-server/automatic-ripping-machine/v2.4_dev/scripts/ubuntu-arm-quiet.sh
 sudo chmod +x ubuntu-arm-quiet.sh
 sudo ./ubuntu-arm-quiet.sh
 ```
```reboot``` 
 to complete installation.