# Setting Up a Raspberry Pi 4B (8GB)

## Resources
* [Raspberry Pi Official Documentation](https://www.raspberrypi.org/documentation/)
    * [GPIO](https://www.raspberrypi.org/documentation/usage/gpio/)
    * [Usage](https://www.raspberrypi.org/documentation/usage/)
    * [Boot modes](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/README.md)
        * [Boot from USB](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/msd.md#:~:text=Note%20that%20although%20the%20option,see%20USB%20device%20boot%20mode.)
    * [Power supply](https://www.raspberrypi.org/documentation/hardware/raspberrypi/power/README.md)
    * [USB](https://www.raspberrypi.org/documentation/hardware/raspberrypi/usb/README.md)
* [Raspberry Pi 4 Getting Started](https://www.youtube.com/watch?v=BpJCAafw2qE)
    * [Crosstalk solutions blog](https://crosstalksolutions.com/getting-started-with-raspberry-pi-4/)

## Install Raspberry Pi OS (SD card)
1. Download NOOBS (New-Out-Of-the-Box Software) from [here](https://www.raspberrypi.org/downloads/raspberry-pi-os/)
1. Unzip the files and navigate to the NOOBS folder (e.g. `https://www.raspberrypi.org/downloads/noobs/`)
1. Copy all of the contents onto a micro SD card (FAT32 format)
    * Recommended card: [Sandisk Extreme 32 GB (UHS-3)](https://www.amazon.com/gp/product/B06XWMQ81P/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)
1. Insert the SD card into the Raspberry Pi 4 and power on
1. Select the first option `Raspberry Pi OS Full`
    * Tip: For more OS options, connect to internet via Ethernet
1. Click `Install` at the top left corner of the screen
    * The install process takes less than 10 minutes (~ 8 min.)
1. After the installation is complete and the Raspberry Pi reboots, follow the prompts to set up the language, time zone, etc.
1. Follow the prompts to install the latest software updates (takes about 15 minutes)

## Troubleshooting
* No Audio
    * Right click the Speaker icon in the top right corner and select `Analog`
* Connect to hidden WiFi on Raspberry Pi OS
    * [Reference](https://www.raspberrypi.org/forums/viewtopic.php?t=250588)
    1. Edit `/etc/wpa_supplicant/wpa_supplicant.conf`
        * Add `scan_ssid=1` under `network`
        * e.g. 
        ```bash
        network={
            ssid="your hidden SSID"
            scan_ssid=1
            psk="your password"
            key_mgmt=WPA-PSK
        }
        ```

## Install Ubuntu 18.04 LTS (Boot from USB)
