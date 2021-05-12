## Upgrading From Older Versions

Upgrading is now possible from version as old as v2.0

All you need to do is move all the new files from this repo into the arm folder `/opt/arm` 
Then insert a disc to start the upgrade process. The process is almost fully automatic. You still need to insert a disc to start the process. 

Sometimes the disc needs to be inserted/ejected twice for this to fully trigger.

If this process fails to update the arm database you may need to run the arm command manually with a disc already inserted.

`sudo -u arm /usr/bin/python3 /opt/arm/arm/ripper/main.py -d sr0`

### Some Notes

For your own clarity sake, it may be best to delete the folder `/opt/arm/arm/ui/static` completely before adding the files from this repo. The reason this is recommended is because previous versions of ARM shipped with a lot of extra files that were not used at all. This made things slightly more cluttered, especially for users who want to customise or tinker with ARM. The newest version of ARM only ships with things it needs, and provides the sources so the end users can obtain those extra sources if they wish.