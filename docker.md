## Setting up ARM in a docker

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

## You can also run a docker manually with the docker run command e.g.
```
  docker run -d \
    --device="/dev/sr0:/dev/sr0" \
    -p "8080:8080" \
    -e UID="1000" -e GID="1000" \
    -v "/home/arm:/home/arm" \
    --cap-add SYS_ADMIN \
    --security-opt apparmor:unconfined \
    --restart "always" \
    --name "arm-rippers" \
    arm-combined:latest
```
You can check if your udev rules are working  via linux logs 

`tail -f /var/log/syslog | grep ARM`

This should show when you insert a disc
```
xxx ARM: container 'arm-rippers' status: "Up 24 seconds"
xxx ARM: Starting rip
```

## This was possible thanks to the work of [Deekue's Repo](https://github.com/deekue/automatic-ripping-machine)

### As a small note

For me personally i had to add the `--privileged` flag to my container for it to fully work, However im very new to docker there may be a better work around to get it to work. But this is how i got it working.
