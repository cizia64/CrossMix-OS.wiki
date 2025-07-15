<a name="page-top"></a>

Here you will find applications and tools included in CrossMix-OS.

# System Tools

![banner system tools](https://github.com/user-attachments/assets/a55a1991-9b24-4efe-b7e7-aeb85c93e14f)


System Tools is the core app of CrossMix-OS, enabling you to customize your OS to match your personal preferences.

## Emulators

- **Auto load state**: Resume your game systematically where you left off.
- **Resume at boot**: Quit and power off completely with the POWER button. Resume where you left off on the next boot.
- **Overlays selector**: Configure your default display for all platforms.
- **PSX Analog detector**: Detects PSX games compatible with analog sticks and sets the right controller configuration.

## LEDs Section

- Configure default LED behavior (persistent after reboot).

## Network

- SFTPGo: [FTP](#FTP) and [HTTP](#HTTP-file-server) file server.
- [SMB](#SAMBA-file-server): network shares file server
- [SSH](#SSH) server.
- Syncthing server
- Tailscale: private VPN
- [Telnet](#Telnet) server
- Display current IP.


## Themes

- Advanced settings:
  - Background collection selector (how to [create your own Background Pack](Advanced-Guides#create-a-new-background-pack)).
  - Icon Pack selector (how to [create your own Icon Pack](Advanced-Guides#create-a-new-icon-pack)).
  - Emulator labels.
  - Themes (a theme switcher similar to the stock one but with preview).
  - Sound settings (enable/disable music and clicks).
  - Hide/show the top-left logo.
- Theme Packs: Theme Packs a combinations of a theme, a bootlogo, an icon pack, a background pack, emulators naming scheme and a style for CrossMix messages. (How to [create your own Theme Pack](Advanced-Guides#themes-packs)).
- Sort Themes alphabetically (for native MainUI selector).

## Tools

- **CPU - Max**: Force CPU to max speed until the next reboot.
- **Cue generator**: Create `.cue` files for PSX `.bin` files ([see FAQ: *Why can't I see my PSX games with .bin extension ?*](FAQ#why-cant-i-see-my-psx-games-with-bin-extension-)).
- **Dot Files cleaner**: This tool will delete all the dot files created by Mac-OS. These files can impact badly how CrossMix works.
- **Favorite - Sort**: Alphabetically sort favorites.
- **M3U - Playlist Generator**: Playlist creator for multi-discs PSX games. ([see FAQ: *What is the optimal way to organize multi-disk games?*](FAQ#what-is-the-optimal-way-to-organize-multi-disk-games)).
- **UDISK format**: Utilize 6GB internal storage (for advanced users only).

## User Interface

- **Best Collection**: Improve look & feel of Best collections by adding platform folder icons and platform renaming.
- **Start Tab**: Select the default tab at boot (Best, Game, Favorite, etc.).
- **Refresh System Tools Menu**: To refresh System Tools Menu (will detect new scripts, new wallpaper/icon packs).


# SSH

![SSHBanner](https://github.com/OnionUI/Onion/assets/47260768/903ea3ab-00fb-4c01-857a-ca5b5ae24f08)

## Overview
SSH provides a secure command line method to communicate with your TrimUI Smart Pro.

SFTP is included and provides a secure file transfer method

## Features

  > Virtual password auth. 

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

  > Encrypted

## Activating

By default SSH is enabled on CrossMix-OS. 

You can however disable / enable it:

Go in `System Tools` -> `NETWORK` -> `SSH` -> `SSH - enable`


## Logging in
Once you've activated your SSH server in "System Tools" you'll now be able to connect using software such as [PuTTY](https://www.putty.org/), [SolarPuTTY](https://www.solarwinds.com/free-tools/solar-putty), [Hyperterm](https://hyper.is/) or [Kitty](http://www.9bis.net/kitty/ndex.md) client. You'll also be able to use an SFTP client to transfer files securely (like [WinSCP](https://winscp.net/eng/downloads.php))

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below (`System Tools` -> `NETWORK` -> `Display IP`)



## Authentication

  > Default username: `root`

  > Default password: `tina` 


## Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. SSH/SFTP is the most secure of the services CrossMix offers to communicate with your device but it is not advisable to leave SSH enabled while using public/open WIFI unless you're activley using it. 

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# FTP

![banner FTP](https://github.com/user-attachments/assets/c026d6dd-7a3b-4cb0-937a-d362282b7bb7)

## Overview
Much like the HTTP server, FTP provides a method of transferring files between your TrimUI Smart Pro and other devices such as a PC/Phone/Tablet. You'll need an FTP client installed on the second device.

## Features
  > File transfer

  > Debugging and troubleshooting

## Activating

Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

## Logging in
Once you've activated your FTP server in "System Tools" you'll now be able to connect using software such as Filezilla, CuteFTP, WinSCP, FireFTP. You'll also be able to use an SFTP client to transfer files securely if SSH is also enabled.

You can simply use "TSP" as target network address otherwise you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`


## Authentication help

  > Default username: `trimui`

  > Default password: `trimui` 


## Notes
On some FTP clients you may need to alter settings or bin files will become damaged when they're transferred, filezilla for example may need to the below setting changing `(Transfer -> Transfer type -> Binary)`

![FZTT](https://github.com/OnionUI/Onion/assets/47260768/62d13812-883c-466d-954a-5ce00b8306f4)


## Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It is not recommended you use FTP on an insecure WIFI network that is open or public as traffic is unencrypted, for this reason we strongly recommend you toggle FTP off when you're on the move!



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# HTTP file server

![banner SFTP](https://github.com/user-attachments/assets/db69e9ae-c1c2-4463-b248-40c989e23b92)

## Overview
The built-in HTTP fileserver will allow you to manage your files through a web browser on your phone, a PC or a tablet. Think of it as a website, hosted by your TrimUI Smart Pro.

## Features

<img src="https://github.com/user-attachments/assets/95866233-b6e0-446d-92ea-e4051cb5799e" width="300">

> Download anything, anywhere.

> Upload anything, anywhere.

> Built in text editor.



## Activating
Go in `System Tools` -> `NETWORK` -> `SFTPGo` -> `SFTPGo Server - enable`

## Logging in
Once you've activated SFTPGo in System Tools you'll now be able to browse to the IP address of your device. The default port is 8080.

You can simply use "TSP" as target network address otheriwse you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`

Open up your favourite web browser and browse to  http://TSP:8080 !

## Authentication help

  > Default username: `admin`

  > Default password: `admin` 


## Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It may not be advisable to use the fileserver on Public/Open WIFI!


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# SAMBA file server

![banner SMB](https://github.com/user-attachments/assets/c9bcdd82-c2a0-453c-a652-5879cd11ddb3)

## Overview
The Samba is a file sharing protocol that provides integrated sharing of files and directories between your TrimUI Smart Pro and your PC (Windows/Unix/Linux). It enables easy access, allowing you to share, access, and modify files as if they were stored locally on your PC. 


## Features

> File transfer

> Mounted drive in Windows

> Instant file visibility

> Customisable share folders

## Activating

For easy use we recommend to use SMB without authentification:
Go in `System Tools` -> `NETWORK` -> `SMB` -> `SMB Server - enable`
> It is not recommended you let SMB without password enabled on an insecure WIFI network that is open or public.

If you want a secure access to your network shares:
Go in `System Tools` -> `NETWORK` -> `SMB` -> `SMB Server (secure) - enable`


## Authentication help

When `SMB Server (secure)` is enabled:

  > Default username: `root`

  > Default password: `trimui` 


## Usage

Samba will provide you a streamlined method of transferring files across to your device. The folders you can access will be hosted by the device, and will be accessible through your file browser within Windows/Linux.

Once you've enabled Samba within "System Tools", it will instantly activate. 

To browse to your shared folders within windows:

> Hit your start button: 

![image](https://github.com/OnionUI/Onion/assets/47260768/95a869e9-1d00-493a-929e-f46f76f64ab0)

> Now, type in the IP address of your MMP in this format: \\\x.x.x.x, e.g: 

![image](https://github.com/OnionUI/Onion/assets/47260768/9cf02397-09fb-4517-8ede-7b6dc44ee2b4)

> Press Enter. It may take a second but an explorer window will open and you'll be met with some pre-configured locations we thought would get you started! 

![image](https://github.com/OnionUI/Onion/assets/47260768/632782d4-b827-44ca-9806-7102a239200f)

> If you have Network File Sharing enabled on Windows, you'll also be able to pin the location to your `quick access` by finding it in the left pane of your explorer window, and clicking `Pin to Quick access`

![image](https://github.com/OnionUI/Onion/assets/47260768/2d5c7366-40ad-4992-ae9d-86e1c9019fb6)

> The shares will now appear in your quick access pane:

![image](https://github.com/OnionUI/Onion/assets/47260768/5cbcaf2c-f4eb-4921-9fc3-17974f0ddf9e)

> The subfolders can also be mapped as network shares by right clicking on "This PC" or "My Computer" and clicking "Map network drive" - Bare in mind you will have the map to a share directory instead of the root; for example: `\\192.168.1.215\screenshots` - Give it a drive letter and it's ready!


## Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It is not recommended you use SMB on an insecure WIFI network that is open or public, for this reason we strongly recommend you toggle SMB off when you're on the move!




![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# Telnet

![TelnetBanner](https://github.com/OnionUI/Onion/assets/47260768/62ee0d6c-1cce-43a4-976a-c8212850bf2f)


## Overview
Telnet provides a simple and unencrypted command line method to communicate with your TrimUI Smart Pro.

## Features

  > Command-Line Interface

  > Scripting and automation

  > Debugging and troubleshooting

## Activating

Go in `System Tools` -> `NETWORK` -> `SMB` -> `TELNET Server - enable`



## Logging in
Once you've activated your telnet server in "System Tools" you'll now be able to connect 

On Windows without any client you can run a cmd and type `telnet TSP` however using software such as [PuTTY](https://www.putty.org/), [SolarPuTTY](https://www.solarwinds.com/free-tools/solar-putty), [Hyperterm](https://hyper.is/) or [Kitty](http://www.9bis.net/kitty/ndex.md) client will give better results.

If "TSP" doesn't work as target address, you'll need the IP of the device, found below `System Tools` -> `NETWORK` -> `Display IP`


## Authentication help

  > Default username: `root`

  > Default password: `tina` 

## Security
Although we've taken every precaution to offer as much security as possible, remember to keep your CrossMix safe. It is not recommended you use telnet on an insecure WIFI network that is open or public as traffic is unencrypted and transported in plain text, for this reason we strongly recommend you toggle telnet off when you're on the move!



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


# Scraper

![banner scraper](https://github.com/user-attachments/assets/2d9a943d-aeac-4125-8acb-bc5e1244b77b)

A missing illustration in your game list? CrossMix Scraper can solve that!

Using WiFi, this app allows you to download game covers without even touching your SD card or a computer.  

## Features

- Automatically download covers from ScreenScraper or TheGameDB
- Media type selection (Boxart, 3D, Screenshot, Title Screen, Marquee, Mix)
- Preferred region selection (will give a priority to the covers from your own region)
- Manage ScreenScraper accounts (less errors and faster when registered/logged in)
- Download all missing covers for the selected platform
- Auto conversion and resize of images for the TrimUI Smart Pro
- Find game match even if your rom is not well named thanks to ScreenScraper CRC search


| <img src="https://raw.githubusercontent.com/schmurtzm/TrimUI-Smart-Pro/main/_assets/scraper.webp" width="300">|
| ------------------------- |
| *Summary screen at end of the scraping* |


## Usage

1. Run Scraper App from Apps section

2. Select a platform by pressing <kbd>A</kbd>


### Controls

Press <kbd>B</kbd> to stop the current scraping (it will wait for last scraping end and will display a summary)

Press <kbd>menu</kbd> to force the scraping exit (no summary displayed)

<p>&nbsp;</p>

> **Remark**
> 
> Scraper can be launched from command line too:
> 
> `"/mnt/SDCARD/System/usr/trimui/scripts/scraper/scrap_screenscraper.sh" MD`



## Configuration


### Media Preference
Choose the desired kind of media.


| Name        | Preview example                                   | 
| ------------------------- | ----------------------------------- | 
| Box Art                   |![scraper_2dbox-63a70d0266f216e7d9d4138d43e0ee5f](https://github.com/user-attachments/assets/7bb53adc-2448-4f79-958c-9c9a14fc6485)      | 
| Screenshot - Title Screen |![scraper_screentitle-539dace2d56d36dff759df1043576167](https://github.com/user-attachments/assets/ca319477-c849-45e0-9842-ec9bf91005fc)| 
| Screenshot - In Game      |![scraper_screenshot-0a591c243c06262b0eedf382c9f5f6a7](https://github.com/user-attachments/assets/62572d0c-5229-4739-8a51-9eb46485e860) | 
| Box Art - 3D              |![scraper_3dbox-cafef02be1a221d2a17c07186aab478c](https://github.com/user-attachments/assets/0d849a4e-be78-4039-a8e6-9ea1726a9a9c)      | 
| Wheel                     |![Untitled](https://github.com/user-attachments/assets/9b829f49-0215-463f-b531-99ca8814d631)      | 
| Marquee                   |![scraper_marquee-9e1e8685e33df1e9a21ae3b05d61633e](https://github.com/user-attachments/assets/85dd779a-5286-4b51-9886-c5eeb4e6e47b)   | 
| ScreenScraper Mix V1      |![scraper_mix1-1202c08c46a22e305f4b00799af75cb5](https://github.com/user-attachments/assets/cd972e59-adff-40ae-8102-c1df45ddd0c3)      | 
| ScreenScraper Mix V2      |![scraper_mix2-90488752a639964e05646f3d3cb6a3c3](https://github.com/user-attachments/assets/003001fc-f8f5-4cd6-b210-88704e2cf8c8)     | 


### Region selection
Choose your preferred region. If no media is found for your country code, other countries will be searched as fallback.

### Toggle background Scraping

Allows to download covers in background, which means that you can use your TrimUI Smart Pro while it is downloading your covers.

### ScreenScraper: account settings

Having a screenscraper account set allows faster scraping and less errors. You can set it by editing the file `sdcard/System/etc/scraper.json` then fill the following fields: `screenscraper_username` & `screenscraper_password`


For example:
```json
{
  "screenscraper_username": "JohnDoe",
  "screenscraper_password": "mypasswordd",
  "Screenscraper_MediaType": "box-2D",
  "Screenscraper_Region": "us",
  "ScrapeInBackground": "false"
}
```

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)



# Video player

- In addition to the Stock video player, CrossMix includes its own Video players based on mpv 0.32.0 (This version is a little old, it doesn't support lua scripts).

mpv can read 1080p video really well.
mpv has been configured to resume video at the same time position.
mpv is able to read streamed video on the web.

mpv launch scripts use gptokeyb to rebind controls into a classical keyboard (credits: PortMaster)

> *Controls :*
> ```
> A/B/Start = play pause
> up = seek 1 minute forward
> down = seek 1 minute backward
> left = seek 5 seconds backward
> right = seek 5 seconds forward
> l1/r1 = prev / next track
> Menu = exit
> ```

> Note:
> 
> Libretro ffmpeg core is also available but it's slow for videos.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


# Music player

- CrossMix includes its own Music based on mpv 0.32.0 (This version is a little old, it doesn't support lua scripts).
When in emulators list, press MENU button, "Edit" to display MUSIC (it is generally located at the end of the emulator list).
Place your tracks into `Roms/MUSIC` folder.
Music player supports playlists, wav, mp3, flac,ogg ,m3u...
When selecting a track, pressing X allows to have a kind of visual equalizer, [credits fraggod](https://blog.fraggod.net/2018/04/12/mpv-audio-visualization.html) 
Libretro ffmpeg core allows funny visual effects for music (but in low resolution)

2 script has been created in CrossMix: 
- Add script to extract music covers from mp3 tags, it will allows to have an image for each mp3 for MainUI
- Add script to generate playlist from a music subfolder: select a music file, press X, select "create m3u playlist", all the tracks from the current subfolder will be added to a playlist created at the root of the MUSIC folder.


mpv launch scripts use gptokeyb to rebind controls into a classical keyboard (credits: PortMaster)

> *Controls :*
> ```
> A/B/Start = play pause
> up = seek 1 minute forward
> down = seek 1 minute backward
> left = seek 5 seconds backward
> right = seek 5 seconds forward
> l1/r1 = prev / next track
> Menu = exit
> ```

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


---------------------------------------------------------------------------------------------------------------------------------------------

*To complete:*
---


# EmuCleaner

- Automatically displays emulators with present ROMs and hides others.
- Run EmuClean after adding a pack of games to update emulator visibility.

# Bootlogo

Credits: Schmurtz
BootLogo flash is available in "BootLogo" app

- Choose and flash your own boot logo with basic verification (file size, format, resolution).
- Add your own logos to `SDCARD/Apps/BootLogo/Images` then run BootLogo app (the import is automatic).

The logo must be in .bmp format not exceeding 6 MB Ideally a resolution of 1280px by 720px. A larger dimension (width or length) is not possible.

Additional information :

Bootlogo app will check these parameters automatically :

-    If the resolution is 1280x720 (less is OK, more will stop the flash process)
-    Check if the file is really a BMP (bitmap) file (to avoid renaming with bad extension)
-    Check if the file size is inferior to 6MB TrimUI default stock bootlogo is included. Press MENU -> Edit to hide the "_BootLogo" item in the emulator list.

**Note: this is not compatible with firmware after 1.0.4 hotfix 6**

# Screen Recorder

- Capture your screen by launching the app. Press L1 + R1 to stop recording or launch the app again.

# Moonlight

- Stream your PC screen to your TrimUI Smart Pro.

# PortMaster

- Manage and install new ports.

# USB Storage Mount

- Access your SD card without removing it from your TrimUI Smart Pro by connecting it via USB.

# Random Game Picker

- Will choose a random game for you (Press A to launch, X to skip, B to quit)




---------------------------------------------------------------------------------------------------------------------------------------------


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

| Previous: [[PortMaster]] |                                              <sup><a href="#page-top">Back to top</a></sup>                                                 | Next up: [[Shortcuts]]
|---------------------------|---------------------------|---------------------------|

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;