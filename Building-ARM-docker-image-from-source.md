## Building an ARM Docker Image  
This requires you to build an image from source. 

### Pre-requisites
1. Instructions tested based on a new Ubuntu 20.10 minimal install 
2. Create the arm user and set a password (arm has to be the 1st user created)  
3. Install Docker, an editor such as Atom or VS Codium, lsscsi, and any other needed utilities as desired  
4. Setup all of your optical drives so that the arm (non-root) user can mount them. Run `lsscsi -g` to verify their mountpoints if you're unsure.  
  -run `sudo mkdir -p /mnt/dev/sr0` and repeat for each device, e.g., sr1, sr2, etc  
  -edit fstab and add an entry for each drive, incrementing the sr* number for each  
  `sudo nano /etc/fstab`     
  `/dev/sr0  /mnt/dev/sr0  udf,iso9660  users,noauto,exec,utf8  0  0`


### Install

From opt/arm (you may need to chmod -R /opt in order to do the git clone without sudo). YMMV - be careful!

`git clone -b docker https://github.com/1337-server/automatic-ripping-machine.git arm`  

Next you'll need to fix the permissions  
```
chmod +x arm/scripts/docker_build.sh
chmod +x arm/scripts/docker-entrypoint.sh
chmod +x arm/scripts/docker_arm_wrapper.sh
chmod +x arm/arm/ripper/main.py
chmod -R 777 arm/docs  
chmod +x arm/scripts/docker_build.sh
```

### Build the image:
`arm/scripts/docker_build.sh`

### Setup the udev rules 
Save a copy of this [udev rule](https://github.com/1337-server/automatic-ripping-machine/blob/docker/setup/docker-arm.rules) into /etc/udev/rules.d
`cd /etc/udev/rules.d`
`sudo wget https://github.com/1337-server/automatic-ripping-machine/blob/docker/setup/docker-arm.rules
Force a reload of udevadm control  
`sudo udevadm control --reload`

### Create the container:
Remember to modify this for YOUR unique configuration!
 ```
docker run -d \
    --device="/dev/sr0:/dev/sr0" \
    --device="/dev/sr1:/dev/sr1" \
    --device="/dev/sr2:/dev/sr2" \
    --device="/dev/sr3:/dev/sr3" \
    --device="/dev/sr4:/dev/sr4" \
    -p "8080:8080" \
    -e UID="1000" -e GID="1000" \
   -v "/home/arm:/home/arm" \
   -v "/home/arm/Music:/home/arm/Music" \
   -v "/home/arm/config:/home/arm/config" \
   -v "/home/arm/logs:/home/arm/logs" \
   -v "/home/arm/media:/home/arm/media" \
    --cap-add SYS_ADMIN \
    --security-opt apparmor:unconfined \
    --restart "always" \
    --name "arm-rippers" \
    arm-combined:latest
```
The UID (1000) and GID (1000) must exist outside the container and have access to the cdrom group. If you created the arm user 1st as the instructions indicated, arm will have the UID 1000 and GID 1000 so you won't have to change this in the docker run command.


### Fix the permissions
`sudo chmod -R 777 /home/arm`

### Edit the .abcde.conf configuration for your music settings  
The default file will be copied into your /home/arm directory (it is a hidden file. Use `sudo nano .abcde.conf` from the home directory, and set the options as desired. Learn more at https://www.andrews-corner.org/abcde/index.html

### Open localhost:8080/setup and create the admin account, then login to the account

ARM should now be fully setup, and ripping should start when a disc is inserted.

Troubleshooting
Nothing happens when I insert a disc

For me personally, I had to add the --privileged flag to my container for it to fully work, However I'm very new to docker there may be a better work around to get it to work. But this is how I got it working.

You can check if your udev rules are working on the host machine via linux logs

`tail -f /var/log/syslog | grep ARM`

This should show when you insert a disc

xxx ARM: container 'arm-rippers' status: "Up 24 seconds"
xxx ARM: Starting rip

If it doesn't, it's likely that your udev isn't setup on the host machine.
Docker is adding jobs but no files are created

Check the docker to make sure both the UID and GID match to a user outside of the container, and the user has write permissions to the media directory. You may need to chmod your media/music directories outside of the container.

### This docker is possible thanks to [deekue's repo](https://github.com/deekue/automatic-ripping-machine)
