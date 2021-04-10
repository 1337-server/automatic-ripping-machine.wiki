# Setting up ARM in a docker

## Building an ARM docker image
This requires you to build and image from source. To do this You must already have docker installed

You will need to clone the docker branch to your server/computer
   ```
   git clone -b docker https://github.com/1337-server/automatic-ripping-machine arm
   ```
This will get all of the files needed to build the image

You will need to fix permissions of the files
   ```
   chmod +x arm/scripts/docker_build.sh
   chmod +x arm/scripts/docker-entrypoint.sh
   chmod +x arm/scripts/docker_arm_wrapper.sh
   chmod +x arm/arm/ripper/main.py
   ```
   We then need to make sure we have write permissions on the apprise and arm.yaml
   ```
   chmod -R 777 arm/docs
   ```

You can then start building the image

   ```
   chmod +x arm/scripts/docker_build.sh
   arm/scripts/docker_build.sh
   ```

Once the image completes successfully, you can then run/add the container with the docker run command or via a gui like portainer
Remember to allow -p 8080 inside the container to something outside.

You will also need to run to setup the udev rules. 
   ```
    setup/docker-setup.sh
   ```
This will trigger on the host machine loading a disc. Udev will then trigger `/opt/arm/scripts/docker_arm_wrapper.sh sr0` which will then either try to start the arm container or create one from a build that has already been made.

### You can also run a docker manually with the docker run command e.g.
```
  docker run -d \
    --device="/dev/sr0:/dev/sr0" \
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
The final step is to install lsscsi on the host machine.
`sudo apt install lsscsi`

**The UID (1000) and GID (1000) must exist outside the container and have access to the cdrom group. You can change this, but there must be an arm user on the host machine matching the UID and GID you have in your docker run command.**

## Pulling a prebuilt docker image

A pre-built image has been added to docker hub [HERE](https://hub.docker.com/r/1337server/automatic-ripping-machine).

You will still need to setup a dev rule on the host machine that triggers the docker to run a command to start the rip.
 - On the **host machine** Copy [udev rule](https://github.com/1337-server/automatic-ripping-machine/blob/docker/setup/docker-arm.rules) to /etc/udev/rules.d/docker-arm.rules
 - On the **host machine**  Make sure [/opt/arm/scripts/docker_arm_wrapper.sh ](https://github.com/1337-server/automatic-ripping-machine/blob/docker/scripts/docker_arm_wrapper.sh) exists in this path.

Now create the container with.
 ```
 docker run -d \
    -p "8080:8080" \
    -e UID="1000" -e GID="1000" \
    -v "/home/arm:/home/arm" \
    -v "/home/arm/Music:/home/arm/Music" \
    -v "/home/arm/config:/home/arm/config" \
    -v "/home/arm/logs:/home/arm/logs" \
    -v "/home/arm/media:/home/arm/media" \
    --device="/dev/sr0:/dev/sr0" \
    --privileged \
    --restart "always" \
    --name "arm-rippers" \
    1337server/automatic-ripping-machine:latest
```

**The UID (1000) and GID (1000) must exist outside the container and have access to the cdrom group. You can change this, but there must be an arm user on the host machine matching the UID and GID you have in your docker run command.**

### Set up drives

  Create mount point for each dvd drive.
  If you don't know the device name try running `dmesg | grep -i -E '\b(dvd|cd)\b'`.  The mountpoint needs to be /mnt/dev/<device name>.
  So if your device name is `sr0`, set the mountpoint with this command:
  ```bash
  sudo mkdir -p /mnt/dev/sr0
  ```
  Repeat this for each device you plan on using with ARM.

  Create entries in /etc/fstab to allow non-root to mount dvd-roms
  Example (create for each optical drive you plan on using for ARM):
  ```
  /dev/sr0  /mnt/dev/sr0  udf,iso9660  users,noauto,exec,utf8  0  0
  ```

The final step is to install lsscsi on the host machine.
`sudo apt install lsscsi`

ARM should now be fully setup, and ripping should start when a disc is inserted.



# Troubleshooting

## Nothing happens when i insert a disc

For me personally i had to add the `--privileged` flag to my container for it to fully work, However i'm very new to docker there may be a better work around to get it to work. But this is how i got it working.

You can check if your udev rules are working on the host machine via linux logs 

`tail -f /var/log/syslog | grep ARM`

This should show when you insert a disc
```
xxx ARM: container 'arm-rippers' status: "Up 24 seconds"
xxx ARM: Starting rip
```
If it doesnt you udev isnt setup on the host machine.


## Docker is adding jobs but no files are created
Check the docker to make sure both the UID and GID match to a user outside of the container, and the user has write permissions to the media directory.
You may need to chmod your media/music directories outside of the container. 

## Changing where the docker puts files
**DO NOT try to change these paths in the arm.yaml** 

Instead change the containers volume paths. 
These can be changed to suit your needs
```
    -v "/my-music-path:/home/arm/Music" \
    -v "/my-config-path:/home/arm/config" \
    -v "/my-logs-path:/home/arm/logs" \
    -v "/my-media-path:/home/arm/media" \
```

## This was possible thanks to the work of [Deekue's Repo](https://github.com/deekue/automatic-ripping-machine)
