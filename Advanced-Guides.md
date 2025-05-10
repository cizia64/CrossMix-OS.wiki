<a name="page-top"></a>

Table of Contents
=================

* [Advanced Users](#advanced-users)
  * [TrimUI "Best" collection](#trimui-best-collection)
    * [To create your own best collection](#to-create-your-own-best-collection)
  * [Converting CD games to CHD](#converting-cd-games-to-chd)
* [Devs](#devs)
  * [TrimUI Smart Pro toolchains](#trimui-smart-pro-toolchains)
  * [Steps to add a new emulator in CrossMix\-OS](#steps-to-add-a-new-emulator-in-crossmix-os)
  * [Running Love2D Games from a Remote Session](#running-love2d-games-from-a-remote-session)
* [Content creators](#content-creators)
  * [Help on theme creation](#help-on-theme-creation)
  * [Create a new icon pack](#create-a-new-icon-pack)
  * [Create a new Background Pack](#create-a-new-background-pack)
  * [Create a new bootlogo](#create-a-new-bootlogo)
  * [Themes packs](#themes-packs)
    * [How to create a new Theme Pack:](#how-to-create-a-new-theme-pack)
  * [How to create a new Overlay](#how-to-create-a-new-overlay)



<h1 align="center">Advanced Users</h1>

![Advanced](https://user-images.githubusercontent.com/98862735/178853223-10d53d46-3d80-4d44-95d6-3cd345a730e1.png)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## TrimUI "Best" collection

MainUI offers the possibility to create a kind of collections of games called "Best".

CrossMix includes "Best Demo Collection" which is a perfect example to create your own multisystem Best collection. 

It includes an universal script which will find the right emulator depending the sub-folder where is located the rom.

This universal script also supports rom shortcuts: you can create a simple text file containing a target rom path. [VB Racing](https://github.com/cizia64/CrossMix-OS/blob/main/Best/Free%20Games%20Collection/Roms/VB/VB%20Racing%20-%20shortcut%20example.txt) in "Best Demo Collection" is a good illustration.

### To create your own best collection

You can easily use the "Best Demo Collection" folder as template to create your own collection:
- Duplicate the `SDCARD/Best/Free Games Collection` folder and rename it (in this example we'll take "My Best Games")
- Edit the label in `SDCARD/Best/My Best Games/config.json` with "My Best Games"
- Put your Roms in `SDCARD/Best/My Best Games/Roms/[SYSTEM]` where `SYSTEM` is the same name as the official rom folder corresponding to this rom. (for SNES for example it will be `SFC`). It's key sensitive and the folder name will be use to determin which emulator should be used.
- If you don't want to duplicate existing roms from your Roms folder then you can use shortcuts as mentioned above.
- Restart your device or MainUI

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## Converting CD games to CHD

CHD are probably the best way to store your PSX games: this file format is compressed but not destructive. 

This procedure explains hox to convert your cue + bin files to chd:

1. Extract [chdman 0.251](https://github.com/anzz1/DotUI-X/files/11522389/chdman.zip) anywhere.
2. Put your CUE/BIN images to the "chdman" folder.
3. Click on "cue2chd" and wait for it to finish.
4. Copy the resulting .chd files to the rom folder.

<p>&nbsp;</p>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Devs</h1>

![development](https://user-images.githubusercontent.com/7110113/184558441-dc2783c1-0447-489d-9bde-b99d63b6d4b7.png)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## TrimUI Smart Pro toolchains

**Official TrimUI Toolchain:**
- https://github.com/trimui/toolchain_sdk_smartpro/releases

**CrossMix Toolchain:**
- https://github.com/cizia64/CrossMix-OS/tree/main/_assets/toolchain

**Maxwell-SS's Trimui Smart Pro Build System:** (includes a sample app to compile)
- https://github.com/Maxwell-SS/trimui-smart-pro-build-system

**Shaun (minUI) Toolchain:**
- https://github.com/shauninman/union-tg5040-toolchain

**s0ckz toolchain:**
- https://github.com/s0ckz/trimui-smart-pro-toolchain

**PortMaster toolchain:**
- https://portmaster.games/docker.html#64-bit-arm

**Golang Trimui Smart Pro Toolchain:**
- https://github.com/anibaldeboni/trimui-smart-pro-toolchain

**Create debian based aarch64 chroots on linux (by Christian Haitian):**
https://github.com/christianhaitian/arkos/wiki/Building#to-create-debian-based-chroots-in-a-linux-environment

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## Steps to add a new emulator in CrossMix-OS

- Add the core lib file (.so)
- Add the  core info file (.info)
- Create Emulators launcher
- Create Rom folder
- Create the Imgs folder
- Create a core override (with max-ratio overlay)
- Generate the overlays config files (/RetroArch/.retroarch/overlay/_overlays_generator.sh)
- Add the corresponding overlays (i.e. RetroArch/.retroarch/overlay/DAPHNE_max-ratio.png)
- Add Emu icons for each icon pack
- check if the corresponding logo exists in Icons\Default\Logos (will be used for scraper emulator images and for folders images on free games)
- Add backgrounds for each background pack
- Update core_folders.csv with core config path (will be used to find "directory override" in subolfolders (FolderOverrideFinder.sh))
- Update emulator database: SDCARD\System\usr\trimui\scripts\emulators_list.db (will be used to rename emu labels in System Tools)
- run _assets\scripts\gitkeep_generator.ps1 (to keep empty folders in Github)
- Document this new emulator in wiki emulators section (in table and in detailed description below the tables)

## Running Love2D Games from a Remote Session

Crossmix comes with love2d runtime out of the box so, as long as the necessary environment variables are set, your game will run just fine.

```
#!/bin/sh

controlfolder=/mnt/SDCARD/Apps/PortMaster/PortMaster

source $controlfolder/device_info.txt
source $controlfolder/control.txt
source $controlfolder/runtimes/love_11.5/love.txt

$LOVE_RUN <path-to-love-file-or-folder>
```

**NOTE** When running this from a remote session, you might need to stop the MainUI, otherwise booth programs will be trying to write to the Display and you will get a blinking effect.

`killall -9 runtrimui.sh MainUI`

**NOTE** There might be a better solution to the problem above. 


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


<h1 align="center">Content creators</h1>

![banner content creators](https://github.com/user-attachments/assets/5b91e9a6-98d5-4ca6-8f81-99bc9c2fb5a6)



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


## Help on theme creation

Here you'll find a description of the different fonts used in the `config.json` of each theme:


<a href="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/_assets/themes/fonts%20description.png" target="_blank">
  <img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/_assets/themes/fonts%20description.png" width="350">
</a>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)



## Create a new Icon Pack

Adding a new Icon Pack in CrossMix it's really simple: add your icon folder and refresh "System Tools" menu, that's all ;)

Detailed steps:

- Create a new subolder in "Icons" folder, for example you'll have `SDCARD/Icons/My new Icon Pack/Emus`
- Copy all your new icons in it and create a `preview.png` in `SDCARD/Icons/My new Icon Pack`
- Then go in `System Tools` -> `USER INTERFACE` -> `Refresh System Tools Menu`
- You'll find your new pack in  `System Tools` -> `THEME` -> `ADVANCED SETTINGS` -> `ICONS`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


## Create a new Background Pack

Adding a new Background Pack in CrossMix it's really simple: add your background folder and refresh "System Tools" menu, that's all ;)

Detailed steps:

- Create a new subolder in "Backgrounds" folder, for example you'll have `SDCARD/Backgrounds/My new Backgrounds Pack`
- Copy all your new backgrounds in it (one per emulators in uppercase) and create a `preview.png` in `SDCARD/Backgrounds/My new Backgrounds Pack`
- Then go in `System Tools` -> `USER INTERFACE` -> `Refresh System Tools Menu`
- You'll find your new pack in  `System Tools` -> `THEME` -> `ADVANCED SETTINGS` -> `BACKGROUNDS`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)




## Create a new bootlogo

- Create a new .bmp file in SDCARD/Apps/BootLogo/Images
- The max resolution is 720p (1280x720). Smaller resolution is OK, more will stop the flash process
- Check if the file size is inferior to 6MB 
- The bmp file must be in 24 bit depth to avoid bootlogo corruption
- Run the "BootLogo" application.

> Example of .bmp file in 24 bit depth when saved with paint.net:

<a href="https://github.com/user-attachments/assets/a4c8e0d9-5c6b-4f34-a16f-9fcf10e0104d" target="_blank">
  <img src="https://github.com/user-attachments/assets/a4c8e0d9-5c6b-4f34-a16f-9fcf10e0104d" width="350">
</a>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## Themes packs

Theme packs are simple config files which allows to configure many graphical aspects in one click from "System Tools" app.

A Theme Pack is a selection of:

- a packname: used for system icon, for apps assets such as infoscreen, system tools, user guide, Windows SD card icon
- a theme: used to apply theme but also for SDL2image font
- a bootlogo: Pick a bootlogo file from "Apps/BootLogo/Images/"
- an icon: name of the folder which contains the desired icon collection
- a background: name of the folder which contains the desired background collection
- global style (for crossmix messages, help app, System Tools app) 
- an emulabels: choose if you want to display Emulators labels or not (option not available currently)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

### How to create a new Theme Pack:

Theme Packs are very easy to create: just create a new .sh file into `SDCARD/Apps/SystemTools/Menu/THEME##THEME PACK SELECTOR/` with the variables mentioned below.

A Theme Pack looks [like this](https://github.com/cizia64/CrossMix-OS/blob/main/Apps/SystemTools/Menu/THEME%23%23THEME%20PACK%20(value)/Burst!.sh).

So it's very easy to create, for example:

```shell

#################################################   THEME PACK CONFIGURATION   #################################################
# packname: Just a name to identify the current Theme Pack
# style: 2 styles available: "Default" and "CrossMix - Refreshed",
#        used for apps assets such as infoscreen, system tools, user guide, firmware wizard or Windows SD card icon.
# theme: Used to apply theme but also for infoscreen.sh font (use a folder name from /Themes).
# bootlogo: Pick a bootlogo file from "Apps/BootLogo/Images/", enter the name with the extension.
# icon: Name of the folder which contains the desired icon collection (use a folder name from /Icons).
# background: Name of the folder which contains the desired background collection (use a folder name from /Backgrounds).
# emulabels: Choose if you want to display Emulators labels or not.
#        use the label script name from "Apps\SystemTools\Menu\ADVANCED SETTINGS##EMULATOR LABELS (value)" (without extension).

packname="Burst!"
style="CrossMix - Refreshed"
theme="Burst!"
bootlogo="Burst!.bmp"
icon="Burst!"
background="Burst!"
emulabels="No names"

################################################################################################################################

. /mnt/SDCARD/System/usr/trimui/scripts/themepack_apply.sh

```

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)





## How to create a new Overlay

CrossMix-OS still has many overlays to implement. This tutorial will explain how to add overlays for a platform:

- Find a platform where overlays are missing
 - To do this, go into `SDCARD/RetroArch/.retroarch/overlay` folder
 - Find a .cfg file where the corresponding .png files (with the same name) is missing
 - For example if you SEGA32X_max-ratio.cfg but no SEGA32X_max-ratio.png it means that this overlay is missing.
- Run a game, if you have choosen a file suffixed with "_max-ratio.cfg" then integer scale must be OFF (you can toggle it in RetroArch menu: `Settings` -> `video` -> `Scaling`)
- Make a screenshot of your running game: `/mnt/SDCARD/System/bin/fb2png -p /mnt/SDCARD/$(date +'%Y%m%d-%Hh%M-%S').png`
- Create your overlay, thanks to the screenshot you can see if the screen displayed by the core fits with your overlay.
- Copy your overlay to `SDCARD/RetroArch/.retroarch/overlay` and name it `[Rom Directory]_max-ratio.png`
- Test it by enabling the "_max-ratio.cfg" in retroarch menu or just apply "overlays - max ratio" from `System Tools` app -> `EMULATORS` -> `OVERLAYS`


> Note
>
> If you don't see the .cfg file in overlay folder for your target emulator, then run a game on this emulator, make a new "Directory Override" and then run this script: 
> `/mnt/SDCARD/RetroArch/.retroarch/overlay/_overlays_generator.sh` from SSH. It will generate automatically the .cfg files for this emulator.


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

| Previous: [[FAQ]] |                                              <sup><a href="#page-top">Back to top</a></sup>                                                 | Next up: [[About]]
|---------------------------|---------------------------|---------------------------|

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;
