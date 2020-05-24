# Setting Up Dual Boot on MacBook Pro (Catalina, Ubuntu 18.04)

## Reinstall latest macOS from recovery
#### References
* [macOS Recovery Instructions](https://support.apple.com/en-us/HT204904)
* [Setting up dual boot Ubuntu/Mac](https://www.lifewire.com/dual-boot-linux-and-mac-os-4125733)
* [Dual boot setup w/swap instructions](https://www.maketecheasier.com/install-dual-boot-ubuntu-mac/)

1. Reboot in Recovery mode
    * CMD+OPTION+R
1. Use Disk Utility to erase the hard drive as needed
    * Click `View` in top left and then select `Show all devices`
    * Select the hard drive, then click `Erase`
    * Set the new drive name and choose MacOS (Journaled)
        * This will automatically be changed to APFS for newer OS installs
1. Quit Disk Utility
1. Select reInstall MacOS and follow all prompts to install latest OS

## Install Ubuntu 18.04
#### References
* [Dual boot instructions w/Ubuntu Swap instructions](https://www.maketecheasier.com/install-dual-boot-ubuntu-mac/)
* [Fix boot order if Ubuntu loads automatically](https://www.rodsbooks.com/refind/bootcoup.html#efibootmgr)

1. Use Etcher to make bootable USB from latest Ubuntu 18.04 .iso file
1. Install rEFInd from SourceForge
    * Must first disable SIP in recovery mode (reboot with CMD+R)
    * Open terminal and type: `csrutil disable`
1. Reboot with `reboot`
1. Open the downloaded rEFInd folder and run `refine-install` in a terminal
1. Insert bootable Ubuntu 18 USB
1. Restart Mac and it should open into rEFInd boot manager
1. Select the Ubuntu option
1. Follow instructions to install Ubuntu (including a swap partition of ~4GB)
1. Restart and fix boot order using reference above
1. Update Ubuntu: `sudo apt update && sudo apt full-upgrade`

## Configure rEFInd
* [Reference](https://www.rodsbooks.com/refind/configfile.html)

1. Set default OS
    * Locate `refind.conf`
    * See [here](https://askubuntu.com/questions/468483/where-can-i-find-the-refind-conf-configuration-file)
    * Set `timeout -1` (for immediate boot to default, which is previous OS)
    * `default_selection` sets default OS to boot (use string under icon for this param)
        * Default behavior is `+` which loads whichever OS was last loaded
1. At boot, hold `g` to load Ubuntu (Grub), or `m` to load macOS
1. Hold any other key at startup (e.g. `a`) to bring up rEFInd boot manager