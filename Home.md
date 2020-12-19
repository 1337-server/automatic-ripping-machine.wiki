## Overview

Insert an optical disc (Blu-Ray, DVD, CD) and checks to see if it's audio, video (Movie or TV), or data, then rips it.

See: https://b3n.org/automatic-ripping-machine for a more detailed breakdown of how the project started.


## Current Features

- Detects insertion of disc using udev
- Auto downloads keys_hashed.txt and KEYDB.cfg using robobrowser and tinydownloader
- Determines disc type...
  - If video (Blu-Ray or DVD)
    - Retrieve title from disc or OMdb API to name the folder "movie title (year)" so that Plex or Emby can pick it up
    - Determine if video is Movie or TV using OMDb API
    - Rip using MakeMKV or HandBrake (can rip all features or main feature)
    - Eject disc and queue up Handbrake transcoding when done
    - Transcoding jobs are asynchronously batched from ripping
    - Send notifications on updates via IFTTT, Pushbullet, Pushover, Discord, Slack, Telegram and many more! 
  - If audio (CD) - rip using abcde  (get discdata and album art form musicbrainz)
  - If data (Blu-Ray, DVD, or CD) - make an ISO backup
- Headless, designed to be run from a server
- Ripping from multiple-optical drives in parallel
- HTML UI to interact with ripping jobs, view logs, etc
- Intel QuickSync support
- NVIDIA NVENC support
- AMD VCE support

