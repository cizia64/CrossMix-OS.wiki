<a name="page-top"></a>



## presentation 


<p align="center">
  <img src="https://raw.githubusercontent.com/PortsMaster/PortMaster-Website/main/logo.svg" width="400">
</p>

PortMaster is an awesome open source project which brings over 1000 games to open source consoles running ArkOS, AmberELEC, Rocknix, MuOS and Knulli. PortMaster is included in CrossMix-OS, however CrossMix-OS is not a supported platform so compatibility varies.

- It includes hundreds of open source and free games ("ready to run") directly downloadable from the PortMaster app.
- It also includes hundreds of open source game engines which allow you to run games if you add your purchased assets.

Some themes of the PortMaster application:
<p align="center">
  <img src="https://raw.githubusercontent.com/PortsMaster/PortMaster-Website/main/content/images/themes.gif" width="400">
</p>

The available game list is located here: https://portmaster.games/games.html

To contribute to their project : https://opencollective.com/portmaster

Due to the fact that ports are compiled for the console and not emulated the performances are generally very good, providing the best experience to rediscover your games.

Game compatibility is not perfect; if you have problems with a port, please contact the CrossMIX-OS team.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


## About compatibility
>
> Why the PortMaster game list is smaller on the TSP compared to other devices ?
> 
> CrossMix-OS is not directly supported by PortMaster. Also, the TSP doesn't include 32bits GPU libraries because AllWinner didn't provide it for this GPU. So ports which require GMloader or box86 are not possible at the current time.
>
> ---
> You'll find here a [PortMaster compatibility list for the TSP](https://docs.google.com/spreadsheets/d/1oCGa4lMDsZD4V7A559urMNcVzCZluptY8lyFmE45w5o/edit?usp=sharing). 
> 
> All the "ready to run" games have been tested. A lot of work still required to test all the games where asset files are needed. 
> 
> Feel free to contact [Cizia](About#core-team) if you want to participate on the filling of this file, contribution are welcome !



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


## How to participate in PortMaster improvement ?
 
You've done some modifications to make a port working ? You want to put some effort to make work a specific port ?

Join us on [PortMaster Discord Server](https://discord.gg/JxYBp9HTAY). 

Once joined, click on this link to arrive directly in the "[PortMaster - TrimUI Beta](https://discord.com/channels/1122861252088172575/1224325700295725188)" channel to discuss with us.

(or find it manually: Channel:  `PortMaster - TrimUI Beta` ->    sub thread: `PortMaster - TrimUI Beta`)

## Portmaster on Crossmix: User Guide

Portmaster's main application for downloading and installing ports can be found in the Apps tab.

Installed Ports are launched from Emulators tab, ports folder.

All Ports
- Lists all released ports
- Ports running on 32bit that are incompatible are automatically filtered out.
- Unfortunately this does not mean every port listed will work as stated in the compatibility section.
- Additional Filters for genre can be activated by pressing X
- Ports in this section may require additional files from a PC or other sources, which will be listed in the info screen.

Ready to run
- These ports require no additional files from other sources

Featured ports
- Favorite ports of the portmaster team.
	
Adding your data for non-ready to run games
- Navigate to SDCARD:/Data/ports/[port name]/
- Follow the instructions found on portmaster site or app game listing for specific files, subfolders and sources.
	
Example of game app listing with runtimes and additional install instructions highlighted.

![sdv2](https://github.com/user-attachments/assets/367d363c-898c-4e73-844e-5ef653b23ccd)


Manage ports
- Uninstall, Reinstall or View extra installation steps for ports you have currently installed.
	
Manually installing Via autoinstaller
- If you prefer to download ports from portmasters website, discord or github. Useful for larger games/runtimes, or for early testing.
- Place the .zip in SDCARD:/Apps/Portmaster/autoinstall
- Run the portmaster app and it will unzip, install and delete the archive afterward.
- Note: If you autoinstall a port without wifi on, portmaster cannot download any additional runtimes that may be needed.
		
Options
- Interface/Audio Change various UI/UX features of the portmaster app. 
- Port Metadata: Refresh will recheck tags and artwork and redownload if they are missing.
- System: Runtimes: Many games may require runtimes, portmaster should check and install them if necessary when downloading games or you can download them in advance via this menu.
- System: Experimental Ports: Ports currently under testing are not listed until you enable this. See portmaster discord "testing-n-dev" channel for more information and to submit bug reports.
- System: Release Channel: Enable/Disable in-progress builds of the portmaster app.

Developing/Testing/Modifying
- Logs for portmaster app SDCARD:/Apps/Portmaster/log.txt
- Logs for specific ports SDCARD:/Data/ports/[port name]/log.txt
- Crossmix looks for and runs shell scripts from SDCARD:/Roms/PORTS/[portname].sh any edits done should be done from this .sh and not the one in the Data/ports folder
	
Known issues
- Some games are known to render at 640x480 or other non native resolutions/scales.
- These issues can sometimes be fixed by adjusting the resolution or setting fullscreen mode from within the games options menu.

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

| Previous: [[Emulators]] |                                              <sup><a href="#page-top">Back to top</a></sup>                                                 | Next up: [[Apps]]
|---------------------------|---------------------------|---------------------------|

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;