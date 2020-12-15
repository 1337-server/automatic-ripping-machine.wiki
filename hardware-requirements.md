
# ARM Requirements

### Arm has very little hardware requirements. All you need is...

- One of the following OS installed
   - Ubuntu Server 18.04 - Needs Multiverse and Universe repositories
   - Debian 10 (buster)
   - Open Media Vault (5.x)
   - Ubuntu 20.04 - Needs Multiverse and Universe repositories
   - **Might work with other Linux distros but this isn't tested
- One or more optical drives to rip Blu-Rays, DVDs, and CDs
- Lots of drive space (I suggest using a NAS like FreeNAS) to store your movies
- Some free time to set everything up
- Thats it!
- Optional extras. None of these are required for ARM to run.
  - For Intel QuickSync Video support you need 6th Gen CPU (Skylake) or newer with QuickSync feature set
  - For AMD VCE support you need RX400, 500, Vega/II, Navi series GPU or better
  - For NVIDIA NVENC support you need GeForce GTX Pascal (1050+) and RTX Turing (1650+, 2060+) series GPU or better

**A small warning that using Intel QuickSync/AMD VCE/NVIDIA NVENC will decrease video quality, but it increases the speed of encoding significantly!**