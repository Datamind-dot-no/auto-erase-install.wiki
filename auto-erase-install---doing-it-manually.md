# How to use - manually
This is what it looks like for a (test) user to install auto-erase-install to erase and reinstall a Mac
***
Download the latest installer pkg from the releases at [[https://github.com/Datamind-dot-no/auto-erase-install/releases]]
[[images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.09.52.png|Screenshot 2021-03-17 at 14.09.52.png]]
***
right-click (or control-click) the downloaded installer package, and choose Open
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.12.42.png|Screenshot 2021-03-17 at 14.12.42.png]]
***
follow the Installer wizard steps, when done the Auto Erase Install window pops up
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.15.52.png|Screenshot 2021-03-17 at 14.15.52.png]]
proceed with the Continue button 
***
You need to enter "I AGREE" in the Confirmation screen to continue
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.16.09.png|Screenshot 2021-03-17 at 14.16.09.png]]
***
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.16.30.png|Screenshot 2021-03-17 at 14.16.30.png]]
***
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.16.40.png|Screenshot 2021-03-17 at 14.16.40.png]]
***
get more feedback for debugging if needed by running 
`tail -f /var/log/auto-erase-install.log`
in a terminal window
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.18.13.png|Screenshot 2021-03-17 at 14.18.13.png]]
***
curl progress while downloading macOS installer can be tracked by running
`tail -f /var/log/auto-erase-install-error.log`
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.19.04.png|Screenshot 2021-03-17 at 14.19.04.png]]
***
erase-install.sh uses osascript to ask for account name on Apple Silicon Macs
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.26.42.png|Screenshot 2021-03-17 at 14.26.42.png]]
***
erase-install.sh uses osascript to ask for account password on Apple Silicon Macs
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.29.21.png|Screenshot 2021-03-17 at 14.29.21.png]]
***
finally wait 10-15 more minutes while macOS installer prepares erase-install
[[/images/auto-erase-install_running-manually/Screenshot 2021-03-17 at 14.32.42.png|Screenshot 2021-03-17 at 14.32.42.png]]
when all goes as expected, the Mac will suddenly reboot to start the macOS reinstall
***

