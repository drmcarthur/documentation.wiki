# Setting Up Windows 95 Games on Windows 10
1. Install DOSBox:
    * Reference: https://www.dosbox.com/download.php?main=1
1. Set up games folder and auto-mount configuration
    * Put `games` folder in `C:\games` (use any folder name you want)
    * Modify DOSBox options file (similar to `~/.bashrc` in Ubuntu)
        * Location: `C:\Program Files (x86)\DOSBox-0.74-3\DOSBox 0.74-3 Options` (or press windows key and type `dosbox`)
        * Add the following under `[autoexec]`
        ```
          mount c c:\games
          mount d e:\ -t cdrom
          c:
        ```
        
        * This mounts the CD drive (`e:\`) as `d` drive and navigates to the `c` drive
    * Now, by default when DOSBox is started, the `c` drive refers to the `c:\games` folder
1. Install a game from CD
    * [Reference](https://www.dosgamers.com/dos/dos-games/tomb-raider)
    1. Open DOSBox
    1. Mount the disk drive and run the install executable
    ```
      d:
      dir .exe/bat (to display exe or bat files)
      install
      <select option from CLI>
      <enter 'c' for drive to install to>
    ```
1. Install Oregon Trail 2
    1. Copy the `DATA` folder to the `c:\games\oregon_trail_2` directory
    1. Modify `OREGONII.ini`
        * Set the path to the DATA folder: `rsrcpath=c:\games\oregon_trail_2\DATA`
    1. Run OTII32.EXE
        * Opens in a black screen, just change focus with `ALT+TAB` and then go back to the window and it will run properly
        * May be able to configure compatibility mode to prevent this issue... not repeatable
