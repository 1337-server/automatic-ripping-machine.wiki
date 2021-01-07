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
   chmod +x arm/setup/docker-setup.sh
   arm/setup/docker-setup.sh
   ```

Once the image completes successfully, you can then run/add the container with the docker run command or via a gui like portainer
Remeber to allow -p 8080 inside the container to something outside.

This was possible thanks to the work of [Deekue Repo](https://github.com/deekue/automatic-ripping-machine)