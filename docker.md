## Pulling a prebuilt docker image

### **This is not compatible with the snap version of docker!**

A pre-built image has been added to docker hub [HERE](https://hub.docker.com/r/1337server/automatic-ripping-machine).

You will still need to set up a dev rule on the host machine that triggers the docker to run a command to start the rip.
 - On the **host machine** Copy [udev rule](https://github.com/1337-server/automatic-ripping-machine/blob/docker/setup/docker-arm.rules) to /etc/udev/rules.d/docker-arm.rules
 - On the **host machine**  make sure [/opt/arm/scripts/docker_arm_wrapper.sh ](https://github.com/1337-server/automatic-ripping-machine/blob/docker/scripts/docker_arm_wrapper.sh) exists in this path.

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

You will then need to visit `http://WEBSERVER_IP:PORT/setup`
This will create the db file and folders, it will also ask you to create an admin account and password. You must create an admin account! ARM won't let you view rips, or settings without an admin account.

ARM should now be fully setup, and ripping should start when a disc is inserted.

## This was possible thanks to the work of [Deekue's Repo](https://github.com/deekue/automatic-ripping-machine)
