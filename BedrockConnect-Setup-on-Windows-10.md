# Setting up BedrockConnect on Windows 10
* References:
    * [YouTube Tutorial](https://www.youtube.com/watch?v=AW5X7-qnvLk)
    * [BedrockConnect GitHub](https://github.com/Pugmatt/BedrockConnect#hosting-your-own-serverlist-server)
    * [mod0Umleitung DNS](https://modzero.github.io/mod0Umleitung/)

## Download and Install mod0Umleitung DNS Server
1. Download `Installer` from [here](https://modzero.github.io/mod0Umleitung/)
1. Run `setup_mod0Umleitung_gui.msi`
1. Double-click the new shortcut for `mod0Umleitun` on the Desktop
1. Click `Start Server` to verify no errors
    * Make sure there are no errors and `Running` is displayed in green at top left
1. Click `Stop Server`

## Download BedrockConnect
1. Download BedrockConnect-setup.zip from [https://github.com/Pugmatt/BedrockConnect/releases](https://github.com/Pugmatt/BedrockConnect/releases)
1. Extract the folder
1. Run `run.bat`
1. If see error: `'java' is not recognized as an internal or external command, operable program or batch file.`
    1. [Download and install Java SDK](https://www.oracle.com/java/technologies/javase-jdk14-downloads.html)
    1. Restart computer upon completion of installer?
    1. In Start menu, search `Environment Variables`
    1. Click `Edit the system environment variables`
    1. In `System Properties` window, select `Advanced` tab
        1. Click `Environment Variables` button at bottom
        1. Under `System Variables`, select `Path` and click `Edit...`
        1. Add `C:\Program Files\Java\jdk-14.0.1\bin` (replace jdk version as needed)
        1. Click `OK` then `OK`
    1. Open a command prompt (<WINDOWS key> + cmd) and run `java`... should get a Usage/help message
1. Click `Allow Access` in Firewall warning prompt.
1. Return to the BedrockConnect-setup folder and find the new `bc_dns.conf` file

## Run the DNS and BedrockConnect Server
1. Start BedrockConnect by clicking `run.bat` in BedrockConnect-setup folder
1. Start `mod0Umleitung`
    * Click `Load Ruleset` and select the `bc_dns.conf` file in the BedrockConnect-setup folder
    * Click `Start Server`