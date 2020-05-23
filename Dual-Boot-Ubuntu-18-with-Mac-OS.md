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
