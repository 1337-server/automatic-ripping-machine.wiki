Nvidia NVENC support comes with HandBrake, All you need to do is check that you have a GeForce GTX Pascal (1050+) and RTX Turing (1650+, 2060+) series GPU or later gpu. And that your drivers are updated to at least 418.81 or later.

You must make sure that ~HandBrake recognizes your GPU  - type 

`HandBrakeCLI --help | grep -A12 "Select video encoder"`

into your ssh/terminal window
If NVENC is enabled should give something similar to
```
   -e, --encoder <string>  Select video encoder:
                               x264
                               x264_10bit
                               nvenc_h264
                               x265
                               x265_10bit
                               x265_12bit
                               nvenc_h265
                               mpeg4
                               mpeg2
                               VP8
                               VP9
HandBrake has exited.
```
Once handbrake recognizes your GPU,
You can use one of the 2 built in profiles in your arm.yaml config.

`H.265 NVENC 2160p 4K` OR `H.265 NVENC 1080p`


You will also need to add the arm user to the video & render groups so that arm can access the NVENC encoder
```
sudo usermod -a -G video arm 
sudo usermod -a -G render arm
```

## HandBrake Official Documentation 
For more detailed information you can read through the official HandBrake documentation [HandBrake Building for linux](https://handbrake.fr/docs/en/1.3.0/developer/build-linux.html)
