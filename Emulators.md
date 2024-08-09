
<a name="page-top"></a>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)



<p>&nbsp;</p>

<h1 align="center">Important Information</h1>

![Roms](https://user-images.githubusercontent.com/98862735/177056430-38a57b7d-2293-4ccd-916c-4a43a8809e70.png)


### Bios files

* Bios files are essential for some systems, should be named exactly as stated below and placed in the root `/BIOS` folder, unless otherwise indicated in a specific systems notes further below. Bios file names and extensions are case sensitive!

### Rom files

* All rom folder names are case sensitive
* The roms on the included TrimUI SD Card are a mixed bag which can lead to incompatibility with some emulators. It is highly recommended to source your own roms to get the most out of the device.
* Rom folder names are case sensitive and differ in CrossMix-OS vs the Stock TrimUI SD Card, copy your roms from system to system if coming from stock (copying the ‘Roms’ folder wholesale from the TrimUI SD card will not fully work).
* Subfolders can be used inside your rom folders but ONLY one level deep (i.e. `Roms/GB/Hacks`). 
* Subfolders cannot have an apostrophe (`'`) in the name. 
* If you add new roms to a system, press <kbd>MENU</kbd> › `Refresh Roms`. 
* To add a game to your Favorites list, highlight the game in the game list and press <kbd>MENU</kbd> › `Add favorites`.


<p>&nbsp;</p>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Consoles</h1>

![Consoles](https://user-images.githubusercontent.com/98862735/177056397-e0f7ec2d-adbd-4862-9361-ac2df58ce8d8.png)

| Manufacturer | Platform                                                                                                                                                                     | Rom Folder<br>(Case Sensitive) | Emulators                                                                                                        | extensions                                                                                        | bios                                                                                                                                                                                                                                                                                                                              |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atari        | [2600](#Atari-2600)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATARI2600.png" width="60">                                   | `ATARI2600`                    | stella_libretro ⭐                                                                                                | <details><summary>ext. list</summary> `a26,bin,rom`</details>                                     | None                                                                                                                                                                                                                                                                                                                              |
| Atari        | [5200](#Atari-5200)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATARI5200.png" width="60">                                   | `ATARI5200`                    | a5200_libretro ⭐                                                                                                 | <details><summary>ext. list</summary> `a52,bin,rom`</details>                                     | <details><summary>Bios list</summary> 5200.rom<br>ATARIBAS.ROM</details>                                                                                                                                                                                                                                                          |
| Atari        | [7800](#Atari-7800)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATARI7800.png" width="60">                                   | `ATARI7800`                    | prosystem_libretro ⭐                                                                                             | <details><summary>ext. list</summary> `a78,bin,rom`</details>                                     | <details><summary>Bios list</summary> 7800 BIOS (U).rom</details>                                                                                                                                                                                                                                                                 |
| Coleco       | [Colecovision](#coleco---colecovision)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/COLECO.png" width="60">                            | `COLECO`                       | bluemsx_libretro ⭐                                                                                               | <details><summary>ext. list</summary> `col,rom,bin`</details>                                     | <details><summary>Bios list</summary> coleco.rom</details>                                                                                                                                                                                                                                                                        |
| Coleco       | [Colecovision](#coleco---colecovision)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/COLSGM.png" width="60">                            | `COLSGM`                       | gearcoleco_libretro ⭐                                                                                            | <details><summary>ext. list</summary> `col,rom,bin`</details>                                     | None                                                                                                                                                                                                                                                                                                                              |
| DIY          | [Uzebox](#uzebox-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/UZEBOX.png" width="60">                                        | `UZEBOX`                       | uzem_libretro ⭐                                                                                                  | <details><summary>ext. list</summary> `uze`</details>                                             | None                                                                                                                                                                                                                                                                                                                              |
| Fairchild    | [Channel F](#fairchild-channel-f)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CHANNELF.png" width="60">                                | `CHANNELF`                     | freechaf_libretro ⭐                                                                                              | <details><summary>ext. list</summary> `bin`</details>                                             | <details><summary>Bios list</summary> sl31253.bin<br>sl31254.bin<br>sl90025.bin</details>                                                                                                                                                                                                                                         |
| GCE          | [Vectrex](#general-consumer-electronics---vectrex)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VECTREX.png" width="60">                                     | `VECTREX`                      | vecx_libretro ⭐                                                                                                  | <details><summary>ext. list</summary> `vec,bin,gam`</details>                                     | None                                                                                                                                                                                                                                                                                                                              |
| Magnavox     | [Videopac G7000](#philips-videopac-g7400)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VIDEOPAC.png" width="60">                      | `VIDEOPAC`                     | o2em_libretro ⭐                                                                                                  | <details><summary>ext. list</summary> `bin`</details>                                             | <details><summary>Bios list</summary> o2rom.bin<br>g7400.bin (maybe, c52.bin and jopac.bin)</details>                                                                                                                                                                                                                             |
| Mattel       | [Intellivision](#mattel---intellivision)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/INTELLIVISION.png" width="60">                   | `INTELLIVISION`                | freeintv_libretro ⭐                                                                                              | <details><summary>ext. list</summary> `bin,int,rom`</details>                                     | <details><summary>Bios list</summary> exec.bin<br>grom.bin</details>                                                                                                                                                                                                                                                              |
| NEC          | [PC Engine](#nec---pc-engine-supergrafx)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PCE.png" width="60">                                     | `PCE`                          | mednafen_pce_fast_libretro ⭐                                                                                     | <details><summary>ext. list</summary> `pce,sgx`</details>                                         | None                                                                                                                                                                                                                                                                                                                              |
| NEC          | [PC Engine CD-Rom](#nec---turbografx-cd)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PCECD.png" width="60">                     | `PCECD`                        | mednafen_pce_fast_libretro ⭐                                                                                     | <details><summary>ext. list</summary> `pce,cue,ccd,chd,iso,sgx`</details>                         | <details><summary>Bios list</summary> syscard3.pce</details>                                                                                                                                                                                                                                                                      |
| NEC          | [PC Engine SuperGrafx](#nec---pc-engine-supergrafx)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SFX.png" width="60">               | `SFX`                          | mednafen_supergrafx_libretro ⭐                                                                                   | <details><summary>ext. list</summary> `pce,cue,ccd,sgx`</details>                                 | <details><summary>Bios list</summary> syscard3.pce</details>                                                                                                                                                                                                                                                                      |
| NEC          | [PC-FX](#nec---turbografx-cd)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PCFX.png" width="60">                                            | `PCFX`                         | mednafen_pcfx_libretro ⭐                                                                                         | <details><summary>ext. list</summary> `bin,chd,ccd,img,sub,cue`</details>                         | <details><summary>Bios list</summary> pcfx.rom</details>                                                                                                                                                                                                                                                                          |
| Nintendo     | [Family Computer Disk System](#nintendo---family-computer-disk-system)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/FDS.png" width="60"> | `FDS`                          | fceumm_libretro ⭐                                                                                                | <details><summary>ext. list</summary> `fds,nes,bin`</details>                                     | <details><summary>Bios list</summary> disksys.rom</details>                                                                                                                                                                                                                                                                       |
| Nintendo     | [NES](#nintendo-entertainment-system-nes)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/FC.png" width="60">                                                  | `FC`                           | fceumm_libretro ⭐, nestopia_libretro, quicknes_libretro, mesen_libretro                                          | <details><summary>ext. list</summary> `nes,fds,fig,bin,unf`</details>                             | None                                                                                                                                                                                                                                                                                                                              |
| Nintendo     | [Nintendo 64](#nintendo-64)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/N64.png" width="60">                                 | `N64`                          | parallel_n64_libretro ⭐, mupen64plus_libretro, mupen64plus standalone                                            | <details><summary>ext. list</summary> `n64,v64,z64`</details>                                     | None                                                                                                                                                                                                                                                                                                                              |
| Nintendo     | Nintendo 64DD<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/N64DD.png" width="60">                           | `N64DD`                        | mupen64plus standalone ⭐                                                                                         | <details><summary>ext. list</summary> `ndd`</details>                                             | <details><summary>Bios info</summary> 64DD_IPL.bin</details>                                                                                                                                                                                                                                                                      |
| Nintendo     | [Satellaview](#nintendo---satellaview)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SATELLAVIEW.png" width="60">                         | `SATELLAVIEW`                  | snes9x_libretro ⭐                                                                                                | <details><summary>ext. list</summary> `sfc`</details>                                             | <details><summary>Bios info</summary> BS-X.bin</details>                                                                                                                                                                                                                                                                          |
| Nintendo     | [Super Nintendo](#nintendo---super-nintendo-entertainment-system-snes)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SFC.png" width="60">                           | `SFC`                          | snes9x_libretro ⭐,   snes9x2002_libretro, snes9x2005_libretro, mednafen_supafaust_libretro, chimerasnes_libretro | <details><summary>ext. list</summary> `sfc,smc,fig,mgd,swc`</details>                             | None                                                                                                                                                                                                                                                                                                                              |
| Nintendo     | [Super Nintendo MSU-1](#nintendo---super-nintendo-entertainment-system-snes)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SFCMSU.png" width="60">            | `SFCMSU`                       | snes9x_libretro ⭐                                                                                                | <details><summary>ext. list</summary> `sfc`</details>                                             | None                                                                                                                                                                                                                                                                                                                              |
| Panasonic    | [3DO](#panasonic---3do-interactive-multiplayer-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PANASONIC.png" width="60">                                           | `PANASONIC`                    | opera_libretro ⭐                                                                                                 | <details><summary>ext. list</summary> `bin,cue,iso,wav,chd`</details>                             | <details><summary>Bios info</summary> panafz1.bin<br>panafz10.bin<br>panafz10-norsa.bin<br>panafz10e-anvil.bin<br>panafz10e-anvil-norsa.bin<br>panafz1j.bin<br>panafz1j-norsa.bin<br>goldstar.bin<br>sanyotry.bin<br>3do_arcade_saot.bin<br><a href="https://docs.libretro.com/library/4do/#bios">More details here</a></details> |
| SEGA         | [Dreamcast](#dreamcast---vmu-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/DC.png" width="60">                                      | `DC`                           | flycast_libretro ⭐, flycast standalone                                                                           | <details><summary>ext. list</summary> `cdi,chd,gdi,bin,elf,img,nrg, raw,xpm,m3u,chd`</details>    | None                                                                                                                                                                                                                                                                                                                              |
| SEGA         | [Master System](#sega---master-system)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MS.png" width="60">                              | `MS`                           | picodrive_libretro ⭐                                                                                             | <details><summary>ext. list</summary> `sms,bin`</details>                                         | <details><summary>Bios list</summary> bios_E.sms (optional)<br>bios_U.sms (optional)<br>bios_J.sms (optional)</details>                                                                                                                                                                                                           |
| SEGA         | [Mega-CD)](#Mega-CD)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SEGACD.png" width="60">                                     | `SEGACD`                       | picodrive_libretro ⭐                                                                                             | <details><summary>ext. list</summary> `bin,ccd,chd,cue,img,iso,sub,wav`</details>                 | <details><summary>Bios list</summary> bios_CD_U.bin<br>bios_CD_E.bin<br>bios_CD_J.bin</details>                                                                                                                                                                                                                                   |
| SEGA         | [Mega Drive](#sega-genesis)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MD.png" width="60">                                    | `MD`                           | picodrive_libretro ⭐, genesis_plus_gx_libretro, genesis_plus_gx_wide_libretro                                    | <details><summary>ext. list</summary> `gen,md,smd,bin,sg`</details>                               | <details><summary>Bios list</summary> bios_MD.bin (optional)</details>                                                                                                                                                                                                                                                            |
| SEGA         | [Mega Drive-MSU](#sega-genesis)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MDMSU.png" width="60">                         | `MDMSU`                        | genesis_plus_gx_libretro ⭐                                                                                       | <details><summary>ext. list</summary> `gen,md,smd,bin,sg`</details>                               | None                                                                                                                                                                                                                                                                                                                              |
| SEGA         | [Mega Drive 32X](#sega---32x)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SEGA32X.png" width="60">                       | `SEGA32X`                      | picodrive_libretro ⭐                                                                                             | <details><summary>ext. list</summary> `32x,smd,md,bin,ccd,cue,img,iso, sub,wav`</details>         | None                                                                                                                                                                                                                                                                                                                              |
| SEGA         | Saturn<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SATURN.png" width="60">                                        | `SATURN`                       | yabasanshiro_libretro ⭐, yabasanshiro standalone                                                                 | <details><summary>ext. list</summary> `chd,cue,bin,mdf,iso,m3u`</details>                         | <details><summary>Bios info</summary> saturn_bios.bin (optional)</details>                                                                                                                                                                                                                                                        |
| SEGA         | [SG-1000](#sega---sg-1000)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SG1000.png" width="60">                                      | `SG1000`                       | genesis_plus_gx_libretro ⭐                                                                                       | <details><summary>ext. list</summary> `sg,bin`</details>                                          | None                                                                                                                                                                                                                                                                                                                              |
| SNK          | [Neo-Geo](#snk---neo-geo)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NEOGEO.png" width="60">                                | `NEOGEO`                       | fbneo_libretro ⭐, fbalpha2012_neogeo_libretro, geolith_libretro                                                  | <details><summary>ext. list</summary> `chd`</details>                                             | <details><summary>Bios list</summary> neogeo.zip</details>                                                                                                                                                                                                                                                                        |
| SNK          | [Neo-Geo-CD](#snk---neo-geo-cd)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NEOCD.png" width="60">                                 | `NEOCD`                        | neocd_libretro ⭐                                                                                                 | <details><summary>ext. list</summary> `bin,ccd,cue,img,iso`</details>                             | <details><summary>Bios list</summary> (000-lo.lo or ng-lo.rom)<br>and (neocd_f.rom or neocd.bin or uni-bioscd.rom)<br>placed in a folder named neocd within the bios folder</details>                                                                                                                                             |
| Sony         | [Playstation](#sony---playstation)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PS.png" width="60">                                  | `PS`                           | pcsx_rearmed_libretro ⭐, duckstation_libretro, swanstation_libretro                                              | <details><summary>ext. list</summary> `iso,bin,ccd,cue,pbp,cbn,img,mdf,m3u,toc,znx,chd`</details> | <details><summary>Bios list</summary> PSXONPSP660.bin<br>scph101.bin<br>scph7001.bin<br>scph5501.bin<br>scph1001.bin (Optional for PCSX-ReARMed, required for other cores)</details>                                                                                                                                              |



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


<h1 align="center">Accessories</h1>

![ADD-ONS-PERIPHERALS](https://user-images.githubusercontent.com/98862735/188319678-b0e38782-ecff-4ac0-b9e8-3ed025c59d1d.png)

| Manufacturer | Platform                                                                                                                                           | Rom Folder<br>(Case Sensitive) | Emulators         | extensions                                                     | bios                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ----------------- | -------------------------------------------------------------- | --------------------------------------------------------------- |
| Nintendo     | [Super Game Boy](#nintendo---super-game-boy)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SGB.png" width="60"> | `SGB`                          | mgba_libretro ⭐   | <details><summary>ext. list</summary> ``</details>             | <details><summary>Bios infos</summary> `sgb_bios.bin`</details> |
| Bandai       | [Sufami Turbo](#bandai---sufami-turbo)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SUFAMI.png" width="60">  | `SUFAMI`                       | snes9x_libretro ⭐ | <details><summary>ext. list</summary> `sfc, st, smc`</details> | <details><summary>Bios infos</summary> `STBIOS.bin`</details>   |





![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Handhelds</h1>

![Handhelds](https://user-images.githubusercontent.com/98862735/177056405-7ccd6fb5-0a49-4ec8-b8da-5dcb280c17f4.png)

| Manufacturer | Platform                                                                                                                                                           | Rom Folder<br>(Case Sensitive) | Emulators                                                              | extensions                                                                | bios                                                                                                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atari        | [Lynx](#atari-lynx)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/LYNX.png" width="60">                                    | `LYNX`                         | handy_libretro ⭐                                                       | <details><summary>ext. list</summary> `bin,lnx`</details>                 | <details><summary>Bios list</summary> lynxboot.img</details>                                                                                                                                  |
| Bandai       | [WonderSwan](#bandai---wonderswan--color)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/WS.png" width="60">                          | `WS`                           | mednafen_wswan_libretro ⭐                                              | <details><summary>ext. list</summary> `ws,wsc,bin`</details>              | None                                                                                                                                                                                          |
| Bandai       | [WonderSwan Color](#bandai---wonderswan--color)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/WSC.png" width="60">             | `WSC`                          | mednafen_wswan_libretro ⭐                                              | <details><summary>ext. list</summary> `ws,wsc,bin`</details>              | None                                                                                                                                                                                          |
| Creatronic   | [Mega-Duck](#welback-holdings---mega-duck-wg-108)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MEGADUCK.png" width="60">                      | `MEGADUCK`                     | sameduck_libretro ⭐                                                    | <details><summary>ext. list</summary> `bin`</details>                     | None                                                                                                                                                                                          |
| DIY          | Arduboy<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ARDUBOY.png" width="60">                           | `ARDUBOY`                      | arduous_libretro ⭐                                                     | <details><summary>ext. list</summary> `hex`</details>                     | None                                                                                                                                                                                          |
| Nintendo     | [Game & Watch](#nintendo---game--watch)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/GW.png" width="60">                      | `GW`                           | gw_libretro ⭐                                                          | <details><summary>ext. list</summary> `mgw`</details>                     | None                                                                                                                                                                                          |
| Nintendo     | [Game Boy](#nintendo---game-boy)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/GB.png" width="60">                              | `GB`                           | gambatte_libretro ⭐, mgba_libretro, gearboy_libretro, tgbdual_libretro | <details><summary>ext. list</summary> `gb,bin`</details>                  | <details><summary>Bios list</summary> gb_bios.bin (optional)</details>                                                                                                                        |
| Nintendo     | [Game Boy Advance](#nintendo---game-boy-advance)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/GBA.png" width="60">             | `GBA`                          | mgba_libretro ⭐, gpsp_libretro, vbam_libretro, vba_next_libretro       | <details><summary>ext. list</summary> `gba,bin`</details>                 | <details><summary>Bios info</summary> gba_bios.bin (required for lr-gpsp, optional for other cores)<br>gb_bios.bin (optional)<br>gbc_bios.bin (optional)<br>sgb_bios.bin (optional)</details> |
| Nintendo     | [Game Boy Color](#nintendo---game-boy-color)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/GBC.png" width="60">                 | `GBC`                          | gambatte_libretro ⭐, mgba_libretro, gearboy_libretro, tgbdual_libretro | <details><summary>ext. list</summary> `gb,gbc,bin`</details>              | <details><summary>Bios list</summary> gb_bios.bin (optional)</details>                                                                                                                        |
| Nintendo     | DS<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NDS.png" width="60">                                | `NDS`                          | Drastic standalone ⭐                                                   | <details><summary>ext. list</summary> `nds,bin`</details>                 | None                                                                                                                                                                                          |
| Nintendo     | [Pokémon mini](#nintendo---pokemon-mini)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/POKEMINI.png" width="60">                | `POKEMINI`                     | pokemini_libretro ⭐                                                    | <details><summary>ext. list</summary> `min`</details>                     | <details><summary>Bios list</summary> bios.min</details>                                                                                                                                      |
| Nintendo     | [Virtual Boy](#nintendo---virtual-boy)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VB.png" width="60">                        | `VB`                           | mednafen_vb_libretro ⭐                                                 | <details><summary>ext. list</summary> `vb,vboy,bin`</details>             | None                                                                                                                                                                                          |
| SEGA         | [Game Gear](#sega---game-gear)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/GG.png" width="60">                            | `GG`                           | genesis_plus_gx_libretro ⭐                                             | <details><summary>ext. list</summary> `gg,sms,bin`</details>              | <details><summary>Bios list</summary> bios.gg (optional)</details>                                                                                                                            |
| SNK          | [Neo-Geo Pocket](#snk---neo-geo-pocket--color)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NGP.png" width="60">                 | `NGP`                          | mednafen_ngp_libretro ⭐                                                | <details><summary>ext. list</summary> `ngp,ngc,bin`</details>             | None                                                                                                                                                                                          |
| SNK          | [Neo-Geo Pocket Color](#snk---neo-geo-pocket--color)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NGC.png" width="60">     | `NGC`                          | mednafen_ngp_libretro ⭐                                                | <details><summary>ext. list</summary> `ngp,ngc,bin`</details>             | None                                                                                                                                                                                          |
| Sony         | Playstation minis<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PSPMINIS.png" width="60">      | `PSPMINIS`                     | PPSSPP standalone ⭐                                                    | <details><summary>ext. list</summary> `iso,pbp,cso`</details>             | None                                                                                                                                                                                          |
| Sony         | PSP<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PSP.png" width="60">                                       | `PSP`                          | PPSSPP standalone ⭐                                                    | <details><summary>ext. list</summary> `img,pbp,bin,iso,cue,cso`</details> | None                                                                                                                                                                                          |
| Watara       | [Watara Supervision](#watara-supervision)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SUPERVISION.png" width="60"> | `SUPERVISION`                  | potator_libretro ⭐                                                     | <details><summary>ext. list</summary> `sv,bin`</details>                  | None                                                                                                                                                                                          |

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Arcade</h1>

![Arcade](https://user-images.githubusercontent.com/98862735/177056379-3680d239-5ee7-4db7-b15d-ea484dcbf93e.png)

| Manufacturer | Platform                                                                                                                                          | Rom Folder<br>(Case Sensitive) | Emulators                                                                                  | extensions                                                        | bios                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Sammy        | Atomiswave<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATOMISWAVE.png" width="60"> | `ATOMISWAVE`                   | flycast_libretro ⭐, Flycast standalone                                                     | <details><summary>ext. list</summary> `chd`</details>             | None                                                                                                               |
| Sega         | Out Run<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CANNONBALL.png" width="60">       | `CANNONBALL`                   | cannonball_libretro ⭐                                                                      | <details><summary>ext. list</summary> `game,88`</details>         | None                                                                                                               |
| Capcom       | [Play System](#capcom---cp-system)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPS1.png" width="60">     | `CPS1`                         | fbalpha2012_libretro ⭐, fbneo_libretro                                                     | <details><summary>ext. list</summary> `chd`</details>             | None                                                                                                               |
| Capcom       | [Play System 2](#capcom---cp-system-ii)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPS2.png" width="60"> | `CPS2`                         | fbalpha2012_libretro ⭐, fbneo_libretro                                                     | <details><summary>ext. list</summary> `chd`</details>             | None                                                                                                               |
| Capcom       | [Play System 3](#capcom---cp-system-iii)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPS3.png" width="60"> | `CPS3`                         | fbalpha2012_libretro ⭐, fbneo_libretro                                                     | <details><summary>ext. list</summary> `ccd,chd,img,sub`</details> | None                                                                                                               |
| SNK          | [Neo-Geo MVS](#snk---neo-geo)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/FBNEO.png" width="60">    | `FBNEO`                        | fbneo_libretro ⭐, fbalpha_libretro                                                         | <details><summary>ext. list</summary> `chd`</details>             | None                                                                                                               |
| SEGA         | Naomi<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/NAOMI.png" width="60">                | `NAOMI`                        | flycast_libretro ⭐, Flycast Standalone                                                     | <details><summary>ext. list</summary> `chd,bin,gdi,raw`</details> | None                                                                                                               |
| IGS          | [IGS](#IGS)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PGM.png" width="60">                      | `PGM`                          | fbneo_libretro ⭐                                                                           | <details><summary>ext. list</summary> `chd`</details>             | None                                                                                                               |
| Arcade       | [MAME](#arcade-systems)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MAME.png" width="60">                   | `MAME`                         | mame_libretro ⭐, mame219_libretro, mame2000_libretro, mame2015_libretro, mame2016_libretro | <details><summary>ext. list</summary> ``</details>                | None                                                                                                               |
| Arcade       | [ARC. MAME](#arcade-systems)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MAME2003PLUS.png" width="60"> | `MAME2003PLUS`                 | mame2003_plus_libretro ⭐                                                                   | <details><summary>ext. list</summary> `.zip`</details>            | <details><summary>Bios list</summary> pgm.zip (for PGM games only like Knights of Valour and DoDonPachi)</details> |
| Arcade       | [MAME2010](#arcade-systems)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MAME2010.png" width="60">       | `MAME2010`                     | mame2010_libretro ⭐                                                                        | <details><summary>ext. list</summary> ``</details>                | None                                                                                                               |
| Arcade       | [Daphne](#daphne-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/DAPHNE.png" width="60">             | `DAPHNE`                       | km_daphne_xtreme_libretro ⭐                                                                | <details><summary>ext. list</summary> `daphne,m2v,ogg`</details>  | None                                                                                                               |


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


<h1 align="center">Computers</h1>

![banner computers](https://github.com/user-attachments/assets/d40e4fb9-afe8-415f-8927-275262cc01ef)


| Manufacturer         | Platform                                                                                                                                                  | Rom Folder<br>(Case Sensitive) | Emulators                | extensions                                                                                                                              | bios                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ------------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ----------------------------- | ---- |
| Amstrad              | [CPC](#amstrad-cpc)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPC.png" width="60">                              | `CPC`                          | cap32_libretro ⭐         | <details><summary>ext. list</summary> `bin,cpr,dsk,cpc`</details>                                                                       | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Apple                | Mac OS<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VMAC.png" width="60">                       | `VMAC`                         | minivmac_libretro ⭐      | <details><summary>ext. list</summary> `img,rom`</details>                                                                               | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Atari                | [8bit](#Atari-8bit)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATARI800.png" width="60">                 | `ATARI800`                     | atari800_libretro ⭐      | <details><summary>ext. list</summary> `a52,asm,atr,atr.gz,atx,bas,bin, car,cas,com,dcm,rom,xex,xfd, xfd.gz,zip`</details>               | <details><summary>Bios list</summary> ATARIOSA.ROM<br>ATARIOSB.ROM<br>ATARIBAS.ROM</details>                                                                                                                                                                                 |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Atari                | [ST](#atari-ststettfalcon-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ATARIST.png" width="60">                      | `ATARIST`                      | hatari_libretro ⭐        | <details><summary>ext. list</summary> `st,stx,ipf,ctr,img,raw,rom, msa,dim`</details>                                                   | <details><summary>Bios list</summary> tos.img</details>                                                                                                                                                                                                                      |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | [Amiga](#commodore---amiga--amiga-cd32--)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/AMIGA.png" width="60">                        | `AMIGA`                        | puae2021_libretro ⭐      | <details><summary>ext. list</summary> `adf,adz,ipf,uae,hdf,hdz,dms, exe,cpio,rom,lha,m3u,zip`</details>                                 | <details><summary>Bios list</summary> kick33180.A500<br>kick34005.A500<br>kick34005.CDTV<br>kick37175.A500<br>kick37350.A600<br>kick39106.A1200<br>kick39106.A4000<br>kick40060.CD32<br>kick40060.CD32.ext<br>kick40063.A600<br>kick40068.A1200<br>kick40068.A4000</details> |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | [Amiga CD](#commodore---amiga--amiga-cd32--)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/AMIGACD.png" width="60">                | `AMIGACD`                      | puae_libretro ⭐          | <details><summary>ext. list</summary> `bin,ccd,cue,img,iso,wav`</details>                                                               | <details><summary>Bios list</summary> kick33180.A500<br>kick34005.A500<br>kick34005.CDTV<br>kick37175.A500<br>kick37350.A600<br>kick39106.A1200<br>kick39106.A4000<br>kick40060.CD32<br>kick40060.CD32.ext<br>kick40063.A600<br>kick40068.A1200<br>kick40068.A4000</details> |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | Amiga CDTV<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/AMIGACDTV.png" width="60">          | `AMIGACDTV`                    | puae_libretro ⭐          | <details><summary>ext. list</summary> `bin,ccd,cue,img,iso,wav`</details>                                                               | <details><summary>Bios list</summary> kick33180.A500<br>kick34005.A500<br>kick34005.CDTV<br>kick37175.A500<br>kick37350.A600<br>kick39106.A1200<br>kick39106.A4000<br>kick40060.CD32<br>kick40060.CD32.ext<br>kick40063.A600<br>kick40068.A1200<br>kick40068.A4000</details> |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | [Commodore 64](#commodore-64vic-20pet)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/C64.png" width="60">            | `C64`                          | vice_x64_libretro ⭐      | <details><summary>ext. list</summary> `arc,ark,bin,c64,crt,d64,d71,d81, dmp,g64,lnx,nbz,nib,p00,prg, reu,sda,sfx,t64,tap,z64`</details> | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | [PET](#commodore-64vic-20pet)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPET.png" width="60">                             | `CPET`                         | vice_xpet_libretro ⭐     | <details><summary>ext. list</summary> `a0,b0,crt,d64,d81,prg,tap,t64`</details>                                                         | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | Plus/4<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CPLUS4.png" width="60">                     | `CPLUS4`                       | vice_xplus4_libretro ⭐   | <details><summary>ext. list</summary> `crt,d64,g64,lnx,prg,tap,z64`</details>                                                           | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Commodore            | [Vic-20](#commodore-64vic-20pet)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VIC20.png" width="60">                      | `VIC20`                        | vice_xvic_libretro ⭐     | <details><summary>ext. list</summary> `crt,d64,prg,t64,tap,d81`</details>                                                               | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Intelligent Software | Enterprise 128<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ENTERPRISE.png" width="60"> | `ENTERPRISE`                   | ep128emu_core_libretro ⭐ | <details><summary>ext. list</summary> `img,dsk,tap,dtf,cas,wav,tvcwav, cdt,tzx,bas,com,trn,128,.`</details>                             | <details><summary>Bios info</summary> <a href="https://docs.libretro.com/library/ep128emu/#bios">Enterprise BIOS</a></details>                                                                                                                                               |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Microsoft            | [MSX](#ascii-corporation--microsoft---msx)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MSX.png" width="60">                              | `MSX`                          | bluemsx_libretro ⭐       | <details><summary>ext. list</summary> `mx1,rom,dsk,col,cas`</details>                                                                   | <details><summary>Bios info</summary> Databases and Machines folders from a full installation of blueMSX (more info here)</details>                                                                                                                                          |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Microsoft            | [MSX2](#ascii-corporation--microsoft---msx)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/MSX2.png" width="60">                           | `MSX2`                         | bluemsx_libretro ⭐       | <details><summary>ext. list</summary> `mx2,rom,cas,dsk`</details>                                                                       | <details><summary>Bios info</summary> Databases and Machines folders from a full installation of blueMSX (more info here)</details>                                                                                                                                          |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Microsoft            | [Dos](#microsoft---ms-dos)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/DOS.png" width="60">                           | `DOS`                          | dosbox_pure_libretro ⭐   | <details><summary>ext. list</summary> `pc(exe                                                                                           | com                                                                                                                                                                                                                                                                          | iso | bin | mdf | ima | img | gog | dsk | z5  | z8  | bas | dat), dos(exe | com | iso | bin | mdf | ima | img | gog | dsk | z5  | z8  | bas | dat), wad,game,zip`</details> | None |
| NEC                  | [PC-8801](#nec---pc-8000--pc-8800-series-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PC88.png" width="60">                 | `PC88`                         | quasi88_libretro ⭐       | <details><summary>ext. list</summary> `d88,88d,m3u`</details>                                                                           | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| NEC                  | [PC-9801](#nec---pc-98-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PC98.png" width="60">                 | `PC98`                         | nekop2_libretro ⭐        | <details><summary>ext. list</summary> `d98,98d,fdi,fdd,2hd,tfd,d88, 88d,hdm,xdf,dup,cmd,hdi, thd,nhd,hdd,hdn`</details>                 | <details><summary>Bios info</summary> <a href="https://docs.libretro.com/library/neko_project_ii_kai/#bios">PC98 BIOS</a><br>IMPORTANT: Contrary to the link, the Bios files must be placed in BIOS/np2 NOT in BIOS/np2kai</details>                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Palm                 | Palm OS<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PALMOS.png" width="60">                   | `PALMOS`                       | mu_libretro ⭐            | <details><summary>ext. list</summary> `prc,pdb,pqa,img`</details>                                                                       | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Sharp                | [X1](#sharp-x1-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/X1.png" width="60">                           | `X1`                           | x1_libretro ⭐            | <details><summary>ext. list</summary> `dx1,2d,2hd,tfd,d88,88d,hdm, xdf,dup,cmd`</details>                                               | <details><summary>Bios list</summary> IPLROM.X1<br>IPLROM.X1T (need to be placed in a folder named xmil within the BIOS folder)</details>                                                                                                                                    |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Sharp                | [X68000](#sharp-x68000-)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/X68000.png" width="60">               | `X68000`                       | px68k_libretro ⭐         | <details><summary>ext. list</summary> `dim,img,d88,88d,hdm,dup,2hd, xdf,hdf,cmd,m3u,zip,7z`</details>                                   | <details><summary>Bios list</summary> iplrom.dat<br>cgrom.dat<br>iplrom30.dat (optional)<br>iplromco.dat (optional)<br>iplromxv.dat (optional)<br>(need to be placed in a folder named keropi within the BIOS folder)</details>                                              |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Sinclair             | [ZX Spectrum](#sinclair---zx-spectrum)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/ZXS.png" width="60">              | `ZXS`                          | fuse_libretro ⭐          | <details><summary>ext. list</summary> `csw,dsk,fdi,img,ipf,mgt,rom, rzx,scl,slt,sp,tap,trd,tzx, scl,slt,sna,szx,udi,z80`</details>      | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Texas Instruments    | TI-83<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/TI83.png" width="60">                         | `TI83`                         | numero_libretro ⭐        | <details><summary>ext. list</summary> `bin,c,dsk,g,ctg`</details>                                                                       | <details><summary>Bios list</summary> ti83se.rom<br>ti83plus.rom<br>ti83.rom</details>                                                                                                                                                                                       |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Thomson              | MO/TO<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/THOMSON.png" width="60">              | `THOMSON`                      | theodore_libretro ⭐      | <details><summary>ext. list</summary> `fd,k7,m7,qd,sap,m5,wav`</details>                                                                | None                                                                                                                                                                                                                                                                         |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |
| Videoton             | TVC<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/VIDEOTON.png" width="60">                | `VIDEOTON`                     | ep128emu_core_libretro ⭐ | -                                                                                                                                       | <details><summary>Bios info</summary> <a href="https://docs.libretro.com/library/ep128emu/#bios">Videoton TVC BIOS</a></details>                                                                                                                                             |     |     |     |     |     |     |     |     |     |     |               |     |     |     |     |     |     |     |     |     |     |     |                               |      |


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Ports</h1>

![Ports](https://user-images.githubusercontent.com/98862735/177056415-02a5f05e-7e95-4184-900a-c0e7945d9207.png)

| Manufacturer          | Platform                                                                                                                                             | Rom Folder<br>(Case Sensitive) | Emulators               | extensions                                                        | bios |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ----------------------- | ----------------------------------------------------------------- | ---- |
| Themaister            | [Dinothawr](#Dinothawr)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/DINOTHAWR.png" width="60">       | `DINOTHAWR`                    | dinothawr_libretro ⭐    | <details><summary>ext. list</summary> `game`</details>            | None |
| id Software           | [DOOM](#DOOM)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/DOOM.png" width="60">                      | `DOOM`                         | prboom_libretro ⭐       | <details><summary>ext. list</summary> ``</details>                | None |
| Delphine Software     | [Flashback](#Flashback)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/FLASHBACK.png" width="60">       | `FLASHBACK`                    | reminiscence_libretro ⭐ | <details><summary>ext. list</summary> `map,aba,seq,lev`</details> | None |
| ID Software           | [Quake](#Quake)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/TYRQUAKE.png" width="60">                | `TYRQUAKE`                     | tyrquake_libretro ⭐     | <details><summary>ext. list</summary> ``</details>                | None |
| Core Design           | [Rick Dangerous](#Rick-Dangerous)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/XRICK.png" width="60"> | `XRICK`                        | xrick_libretro ⭐        | <details><summary>ext. list</summary> ``</details>                | None |
| Daisuke "Pixel" Amaya | [Cave Story](#Cave-Story)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CAVESTORY.png" width="60">     | `CAVESTORY`                    | nxengine_libretro ⭐     | <details><summary>ext. list</summary> `exe`</details>             | None |

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Virtual Machines</h1>

![Miscellaneous](https://user-images.githubusercontent.com/98862735/188297284-06920728-6a26-414f-832c-2a8f196576e4.png)

| Manufacturer | Platform                                                                                                                                      | Rom Folder<br>(Case Sensitive) | Emulators                                           | extensions                                                                                      | bios                                                                                  |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Virtual      | [ChaiLove](#ChaiLove)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/CHAILOVE.png" width="60">   | `CHAILOVE`                     | chailove_libretro ⭐                                 | <details><summary>ext. list</summary> `chailove, chai`</details>                                | None                                                                                  |
| Virtual      | [EasyRPG](#EasyRPG)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/EASYRPG.png" width="60">      | `EASYRPG`                      | easyrpg_libretro ⭐                                  | <details><summary>ext. list</summary> `ini`</details>                                           | None                                                                                  |
| Virtual      | [LowRes NX](#LowRes-NX)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/LOWRESNX.png" width="60"> | `LOWRESNX`                     | lowresnx_libretro ⭐                                 | <details><summary>ext. list</summary> `nx`</details>                                            | None                                                                                  |
| Virtual      | [Lutro](#Lutro)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/LUTRO.png" width="60">            | `LUTRO`                        | lutro_libretro ⭐                                    | <details><summary>ext. list</summary> `lutro, lua`</details>                                    | None                                                                                  |
| Virtual      | [OpenBOR](#OpenBOR)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/OPENBOR.png" width="60">      | `OPENBOR`                      | OpenBOR Standalone ⭐                                | <details><summary>ext. list</summary> `pak`</details>                                           | None                                                                                  |
| Virtual      | [Pico-8](#Pico-8)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/PICO.png" width="60">           | `PICO`                         | fake08_libretro ⭐, retro8_libretro, Pico-8 Wrapper, | <details><summary>ext. list</summary> `p8, png`</details>                                       | None                                                                                  |
| Virtual      | [ScummVM](#ScummVM)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/SCUMMVM.png" width="60">      | `SCUMMVM`                      | scummvm_libretro ⭐                                  | <details><summary>ext. list</summary> `svm, scummvm(scummvm), residualvm(residualvm)`</details> | <details><summary>Bios infos</summary>scummvm folder (included in CrossMix)</details> |
| Virtual      | [TIC-80](#TIC-80)<br><img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/TIC.png" width="60">            | `TIC`                          | tic80_libretro ⭐                                    | <details><summary>ext. list</summary> `tic`</details>                                           | None                                                                                  |

--------------------------

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

<h1 align="center">Emulators details</h1>



*This page describes the supported emulators and rom formats for each system.*

<p>&nbsp;</p>

<details>
<summary><b>Table of Contents</b> 📃</summary><br/>
<table><td><br/>

- [Arcade Systems](#arcade-systems)
  - [Arcade folder names and Cores Available in CrossMix-OS](#arcade-folder-names-and-cores-available-in-crossmix-os)
  - [**Arcade** (Default) ✔](#arcade-default-)
  - [Arcade - MAME (mame0.219) ⚠](#arcade---mame-mame0219-)
  - [Arcade - MAME2010 (mame0139)](#arcade---mame2010-mame0139)
  - [**Capcom - CP System**](#capcom---cp-system)
  - [**Capcom - CP System II**](#capcom---cp-system-ii)
  - [**Capcom - CP System III**](#capcom---cp-system-iii)
  - [Daphne ⚠](#daphne-)
- [Consoles and PC Systems](#consoles-and-pc-systems)
  - [**Amstrad CPC**](#amstrad-cpc)
  - [Atari 800 ⚠](#atari-800-)
  - [**Atari 2600**](#atari-2600)
  - [**Atari 5200**](#atari-5200)
  - [**Atari 7800**](#atari-7800)
  - [Atari ST/STE/TT/Falcon ⚠](#atari-ststettfalcon-)
  - [**Coleco - ColecoVision**](#coleco---colecovision)
  - [**Commodore 64/VIC-20/PET**](#commodore-64vic-20pet)
  - [**Commodore - Amiga \& Amiga CD32**  ✔](#commodore---amiga--amiga-cd32--)
  - [**Fairchild Channel F**](#fairchild-channel-f)
  - [**General Consumer Electronics - Vectrex**](#general-consumer-electronics---vectrex)
  - [**Magnavox Odyssey 2**](#magnavox-odyssey-2)
  - [**Mattel - Intellivision**](#mattel---intellivision)
  - [**Microsoft - MS-DOS**](#microsoft---ms-dos)
  - [**NEC - PC Engine SuperGrafx**](#nec---pc-engine-supergrafx)
  - [NEC - PC-8000 \& PC-8800 series ⚠](#nec---pc-8000--pc-8800-series-)
  - [NEC - PC-98 ⚠](#nec---pc-98-)
  - [NEC - PC-FX ⚠](#nec---pc-fx-)
  - [**NEC - TurboGrafx-16**](#nec---turbografx-16)
  - [**Nintendo 64**](#nintendo-64)
  - [**Nintendo Entertainment System (NES)**](#nintendo-entertainment-system-nes)
  - [**Nintendo - Super Nintendo Entertainment System (SNES)**](#nintendo---super-nintendo-entertainment-system-snes)
  - [**Nintendo - Virtual Boy**](#nintendo---virtual-boy)
  - [Panasonic - 3DO Interactive Multiplayer ⚠](#panasonic---3do-interactive-multiplayer-)
  - [**Philips Videopac+ G7400**](#philips-videopac-g7400)
  - [**Sega Genesis**](#sega-genesis)
  - [**Sega - Master System**](#sega---master-system)
  - [**Sega - SG 1000**](#sega---sg-1000)
  - [Sharp X1 ⚠](#sharp-x1-)
  - [Sharp X68000 ⚠](#sharp-x68000-)
  - [**Sinclair - ZX Spectrum**](#sinclair---zx-spectrum)
  - [**SNK - Neo Geo**](#snk---neo-geo)
  - [**SNK - Neo Geo CD**](#snk---neo-geo-cd)
  - [**Sony - PlayStation**](#sony---playstation)
  - [Uzebox ⚠](#uzebox-)
- [Handheld Systems](#handheld-systems)
  - [**Atari Lynx**](#atari-lynx)
  - [**Bandai - WonderSwan / Color**](#bandai---wonderswan--color)
  - [**Nintendo - Game \& Watch**](#nintendo---game--watch)
  - [**Nintendo - Game Boy**](#nintendo---game-boy)
  - [**Nintendo - Game Boy Advance**](#nintendo---game-boy-advance)
  - [**Nintendo - Game Boy Color**](#nintendo---game-boy-color)
  - [**Nintendo - Pokemon Mini**](#nintendo---pokemon-mini)
  - [**Sega - Game Gear**](#sega---game-gear)
  - [**SNK - Neo Geo Pocket / Color**](#snk---neo-geo-pocket--color)
  - [**Welback Holdings - Mega Duck WG-108**](#welback-holdings---mega-duck-wg-108)
  - [**Watara Supervision**](#watara-supervision)
- [Add-ons and Peripherals](#add-ons-and-peripherals)
  - [**Bandai - SuFami Turbo**](#bandai---sufami-turbo)
  - [Dreamcast - VMU ⚠](#dreamcast---vmu-)
  - [**NEC - TurboGrafx CD**](#nec---turbografx-cd)
  - [**Nintendo - Family Computer Disk System**](#nintendo---family-computer-disk-system)
  - [**Nintendo - Satellaview**](#nintendo---satellaview)
  - [**Nintendo - Super Game Boy**](#nintendo---super-game-boy)
  - [**Sega - 32X**](#sega---32x)
  - [**Sega CD**](#sega-cd)
- [Miscellaneous](#miscellaneous)
  - [**ASCII Corporation / Microsoft - MSX**](#ascii-corporation--microsoft---msx)
  - [EasyRPG ⚠](#easyrpg-)
  - [OpenBOR ⚠](#openbor-)
  - [**Pico-8**](#pico-8)
  - [**ScummVM**](#scummvm)
  - [**TIC-80**](#tic-80)

</td></table>
</details>



## Arcade Systems

![Arcade](https://user-images.githubusercontent.com/98862735/177056379-3680d239-5ee7-4db7-b15d-ea484dcbf93e.png)

Arcade emulation is a little more complex than your typical console emulation and includes MAME (*Multiple Arcade Machine Emulator*) along with CPS1/2/3 (*Capcom Play System*), SNK Neo Geo (released both as an Arcade cabinet and Home Console), FB (*Final Burn*) and Daphne.

While MAME supports many classic arcade games, for best compatibility and performance, it is recommended to use the CPS and Neo Geo systems (which use dedicated & customised emulators) for those particular games and MAME (or FB) for everything else.

Both MAME and FB require your romsets to be matched exactly to the emulator version so you will need to source the recommended romsets. MAME romsets are not compatible with FB cores (and vice versa) and not every game in a full romset will be playable but the majority will be.  

Arcade roms in general do not play well with save states (some will work but the majority don’t), so auto-loading of save states has been disabled. You can triggers it manually by pressing SELECT + L2 with more chance of success than auto-loading.

MAME and FB both rely on internal databases to translate the rom file name into the displayed game name, some games may be missing from the db.

For more detailed information and tips on Arcade emulation, checkout the awesome [Ultimate Miyoo Mini Arcade Guide](https://www.reddit.com/r/MiyooMini/comments/vfirs8/ultimate_miyoo_mini_arcade_guide_onion_os/) initially made by lordelan for Onion.

Arcade emulators are integrated in CrossMix as follows:

### Arcade folder names and Cores Available in CrossMix-OS

| Folder name  | Cores available                                                                          |
| ------------ | ---------------------------------------------------------------------------------------- |
| MAME2003PLUS | Mame 2003 Plus (0.78plus) / Mame 2003                                                    |
| MAME2010     | Mame 2010 (0.139)                                                                        |
| MAME         | Mame (0.259) / Mame (0.219) / Mame 2000 (0.37b5) / Mame 2015 (0.160) / Mame 2016 (0.174) |
| FBNEO        | FBNEO / FB Alpha                                                                         |
| MESS 2015    | Not created, could be interesting for advanced retrogamers with rare platforms           |

>    Analysis:
>
>    Mame 2003 Plus should cover most of the expectations of the arcade game fans.
>
>    FBNeo/FBalpha will be a great complement for fighting games fans and Netplay/multiplayer
>
>    Mame is the most recent version, it could be interesting for its wide compatibility (to test more recent games or old exotic systems) but it could be slow on the TSP.
>
>    Others Mame versions (2000,2010,2015,2016) are probably less interesting but sometimes some users find something particular in these versions that they are looking for.
>
>    Mess is really powerful to emulate a ton of different old systems but it's an emulator hard to setup.





### Arcade - MAME2003PLUS (0.78plus) ✔

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292473-5ce7149e-2d90-441f-9c17-fc259c674387.png" align="right" width="240">

- Emulator: **lr-mame2003plus** 
- Required rom set version: `MAME 2003-Plus Reference: Full Non-Merged Romsets`
- Rom Folder: `MAME2003PLUS` 
- Extensions: `.zip`
- Bios: `pgm.zip` (for PGM games only like *Knights of Valour* and *DoDonPachi*)
- Samples: Audio Samples for Mame2003Plus should be placed in the `/BIOS/mame2003-plus/samples` folder

> **Notes**
> MAME 2003-Plus (mame078plus) is part of a lineage of codebase forks and ports: this core was forked from MAME 2003, which is itself derived from Xmame 0.78, the X11/Unix port of MAME 0.78.
> 
> Internally using the name “mame078plus”, MAME2003plus is an old version of MAME that became the “golden standard” for a while. A mixture of being easy to run while supporting the most hardware. Many ROMs, especially newer > systems, have known issues with this version.
> 
> The “plus” version has had recent developments that don't break compatibility backported from newer versions of MAME. For this reason, regular MAME2003 ROMs may not work in this version.
> 
> The ROMset for this version may be referred to as “078plus” 

> **Notes about save states**
> MAME does not play well with save states this is a core issue and cannot be fixed. It is recommended to disable 'auto-loading of save states' in the Retroarch menu (and save core overrides).
>
> An onscreen message saying ‘This Game Will Not Work’ is MAME letting you know that the game is not emulated in the MAME version and you will not find a compatible/playable rom for that game.
>
> Current/modern versions of MAME are not compatible with the Miyoo Minis limited hardware specification which is why MAME 2003Plus has been chosen as the default.  
>
> Check out the [MAME overview video](https://www.youtube.com/watch?v=-0riylHkJis) by *RetroBreeze*.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

### Arcade - MAME2010 (mame0139)

<table><td><br/>

- Emulator: lr-mame2010
- Rom Folder: `MAME2010`
- Extensions: `.zip` `.7z`

> **Notes**
>A “middle-ground” version that is still fast enough to be run on weak hardware while having more modern compatibility than 2003 Plus.
>
>Internally using the name “mame0139”, MAME 2010 is an old version of MAME that's a halfway point of being fast while still having a large library. It should not be used on the weaker device.
>
>The ROMset for this version may be referred to as “0.139”.


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

 



### Arcade - MAME (mame0.219) ⚠

<table><td><br/>

- Emulator: **lr-mame219**
- Rom Folder: `MAME`
- Extensions: `.zip` `.7z`

> **Notes**
> 
> The latest libretro MAME version compiled (0.219 on the TSP) best compatibility but more ressource demanding than older versions of Mame (a lot slower than 2003+ for example). 

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>



### Arcade - FBNEO (FBNEO / FB Alpha)

<table><td><br/>

- Emulator: **lr-fbneo**
- Rom Folder: `FBNEO`
- Extensions: `.zip`

> **Notes**
>FBNeo/FBalpha will complement fighting game fans and supports netplay


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

 



### **Capcom - CP System**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190531524-bdbbde6d-2209-4bc5-afde-314041186468.png" align="right" width="200">

- Alias: *CPS-1*
- Emulator: **lr-fbalpha2012**, lr-fbneo
- Required ROM Version: `"FBA Arcade Set v0.2.97.29 for FBA 2012 libretro core"` (use quotes when searching, to find an exact match)
- Rom Folder: `CPS1`
- Extensions: `.zip` `.7z` `.bin/.cue`
- Bios: None
> For best game compatibility, seek out the recommended romset above. Alternative romsets for Final Burn cores may be largely compatible (i.e. v0.2.97.24, v0.2.97.39, v0.2.97.40, v0.2.97.44).

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Capcom - CP System II**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190531654-26fb22b4-27d1-4096-b607-55eb4b2d9797.png" align="right" width="200">

- Alias: *CPS-2*
- Emulator: **lr-fbalpha2012**, lr-fbneo
- Required ROM Version: `"FBA Arcade Set v0.2.97.29 for FBA 2012 libretro core"` (use quotes when searching, to find an exact match)
- Rom Folder: `CPS2`
- Extensions: `.zip` `.7z` `.bin/.cue`
- Bios: None
> For best game compatibility, seek out the recommended romset above. Alternative romsets for Final Burn cores may be largely compatible (i.e. v0.2.97.24, v0.2.97.39, v0.2.97.40, v0.2.97.44).

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Capcom - CP System III**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190531748-f97734d3-96d2-45be-bf65-851bce509b77.png" align="right" width="200">

- Alias: *CPS-3*
- Emulator: **lr-fbalpha2012**, lr-fbneo
- Required ROM Version: `"FBA Arcade Set v0.2.97.29 for FBA 2012 libretro core"` (use quotes when searching, to find an exact match)
- Rom Folder: `CPS3`
- Extensions: `.zip` `.7z` `.bin/.cue`
- Bios: None
> For best game compatibility, seek out the recommended romset above. Alternative romsets for Final Burn cores may be largely compatible (i.e. v0.2.97.24, v0.2.97.39, v0.2.97.40, v0.2.97.44).

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Daphne ⚠

<table><td><br/>

- Emulator: **lr-km\_daphne\_xtreme\_amped**
- Rom Folder: `DAPHNE`  
> **Notes**  
> Check out the [Daphne overview video](https://www.youtube.com/watch?v=aFtvL267D6w) by *RetroBreeze*.
> For more information please visit https://github.com/libretro/daphne.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


<p align="right"><sup><a href="#page-top">Back to top</a></sup></p>

## Consoles and PC Systems

![Consoles](https://user-images.githubusercontent.com/98862735/177056397-e0f7ec2d-adbd-4862-9361-ac2df58ce8d8.png)

### **Amstrad CPC**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190533717-0031945c-eb8b-4aa8-871f-3838de42e562.png" align="right" width="180">

- Emulator: **lr-cap32**
- Rom Folder: `CPC`
- Extensions: `.sna` `.dsk` `.kcr`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Atari 800 ⚠

<table><td><br/>

- Emulator: **lr-atari800**
- Rom Folder: `ATARI800`
- Extensions: `.atr` `.zip` `.7z`
- Bios: `ATARIOSA.ROM` and `ATARIOSB.ROM` and `ATARIBAS.ROM`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


   
### **Atari 2600**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292524-bbaa61be-9e75-448a-9980-72468c45e64b.png" align="right" width="240">

- Alias: Atari Video Computer System (Atari VCS)
- Emulator: **lr-stella**
- Rom Folder: `ATARI2600`
- Extensions: `.a26` `.bin` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Atari 5200**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292538-1aa6d1c9-f615-432b-93b2-c2fc6f5b6984.png" align="right" width="240">

- Alias: *Atari 5200 SuperSystem*
- Emulator: **lr-a5200**
- Rom Folder: `ATARI5200`
- Extensions: `.a52` `.zip` `.7z` `.bin`
- Bios: `5200.rom` and `ATARIBAS.ROM`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Atari 7800**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292545-4f0b8e59-69be-4ea3-8079-00ff418fcaa2.png" align="right" width="240">

- Alias: *Atari 7800 ProSystem*
- Emulator: **lr-prosystem**
- Rom Folder: `ATARI7800`
- Extensions: `.a78` `.zip`
- Bios: `7800 BIOS (U).rom`
> **Notes**  
> Roms must contain headers or they will not function. For an explanation of headers and why they are important, see this [comment](https://github.com/OpenEmu/OpenEmu/issues/4049#issuecomment-560232690)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Atari ST/STE/TT/Falcon ⚠

<table><td><br/>

- Emulator: **hatari**
- Rom Folder: `ATARIST`
- Extensions: `.st` `.msa` `.zip` `.stx` `.dim` `.ipf` (must be lowercase)
- Bios: `tos.img`
> _The plain ST mode only works with TOS 1.00, 1.02, 1.04, or 2.06. STE mode requires any of the TOS versions 1.xx or 2.xx. TOS 3.0x is for TT, and TOS 4.0x is for Falcon._  
> For more information please review [the official core documentation](https://docs.libretro.com/library/hatari/)  

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Coleco - ColecoVision**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292566-4d493846-209b-4515-a1c9-3c440d27129e.png" align="right" width="240">

- Alias: *CBS ColecoVision*
- Emulator: **lr-bluemsx**
- Rom Folder: `COLECO`
- Extensions: `.rom` `.ri` `.mx1` `.mx2` `.col` `.dsk` `.cas` `.sg` `.sc` `.m3u` `.zip` `.7z`
- Bios: `coleco.rom` (Verified working MD5: `2C66F5911E5B42B8EBE113403548EEE7`)

> **Notes**
> 
> The blueMSX core requires the `Databases` and `Machines` folders from a full installation of blueMSX ([more info here](https://docs.libretro.com/library/bluemsx/#bios)) to be placed inside the `BIOS` folder.
> 
> Check out the [ColecoVision overview video](https://www.youtube.com/watch?v=tDtrmM-hLno) by *RetroBreeze*.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Commodore 64/VIC-20/PET**

<table><td><br/>

- Emulator: **lr-vice\_x64**/**lr-vice\_xvic/lr-vice\_xpet
- Rom Folder: `C64`/`VIC20`/`CPET`
- Extensons: `.d64` `.zip` `.7z` `.t64` `.crt` `.prg` `.nib` `.tap`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Commodore - Amiga & Amiga CD32**  ✔

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292584-cdc85cef-c384-4134-91c0-1e87d3360d76.png" align="right" width="240">

- Alias: Amiga CD32
- Emulator: **lr-puae**
- Rom Folder: `AMIGA`/`AMIGACD`
- Extensions: `.adf` `.hdf` `.lha` `.zip` (For CD32: `.bin/.cue` `.iso` `.chd`)
- Bios: `kick33180.A500`, `kick34005.A500`, `kick34005.CDTV`, `kick37175.A500`, `kick37350.A600`, `kick39106.A1200`, `kick39106.A4000`, `kick40060.CD32`, `kick40060.CD32.ext`, `kick40063.A600`, `kick40068.A1200`, and `kick40068.A4000`
> **Notes**  
> For maximum compatibility add ALL above ‘kickstart roms’ to the `/BIOS` folder and ensure they are named exactly as detailed (lowercase).
> See [this link](https://docs.libretro.com/library/puae/) for more information.
> - <kbd>SELECT</kbd> toggles the onscreen keyboard, <kbd>L</kbd> & <kbd>R</kbd> are mapped to the mouse buttons.
> - This emulator will play Amiga CD32 games though some perform better than others.
> - Setting CPU speed to -700 (negative 700) in the Retroarch menu may improve A1200/CD32 performance.
> - Other Core Settings that might be useful for some games are frameskip set to 1, or setting off the blitter wait in Video options.
> - Some games will have stuttering audio or behave very slowly regardless of the CPU speed, frameskip etc. Many of these games will work fine if you find another format for them. .hdf (hard disk files) are the most problematic. .adf or .lha games usually work better although you might have to open RA options to switch or add floppy disks when required. If you find a game that won't run correctly no matter the options you set for it, simply try to find another version in another format.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

### **Fairchild Channel F**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292604-695144e6-ed90-4b7e-a3a8-e29e59dfb714.png" align="right" width="240">

- Alias: *Fairchild Video Entertainment System*
- Emulator: **lr-freechaf**
- Rom Folder: `FAIRCHILD`
- Extensions: `.bin` `.rom` `.chf` `.zip`
- Bios: `sl31253.bin` and `sl31254.bin` and `sl90025.bin`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **General Consumer Electronics - Vectrex**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292611-667e2986-7349-41f0-97af-dee83e0e08ba.png" align="right" width="240">

- Emulator: **lr-vecx**
- Rom Folder: `VECTREX`
- Extensions: `.vec` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Magnavox Odyssey 2**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292626-f4dc1a87-e631-4151-ad56-16dead2f38ca.png" align="right" width="240">

- Alias: *Philips Odyssey 2*, *Philips Videopac G7000*, *Philips Odyssey*, *Odyssey2*
- Emulator: **lr-o2em**
- Rom Folder: `ODYSSEY`
- Extensions: `.bin` `.zip` `.7z`
- Bios: `o2rom.bin`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Mattel - Intellivision**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190532224-87f7dc15-e0df-4d6e-9c3f-8fa8b836e8d4.png" align="right" width="240">

- Emulator: **lr-freeintv**
- Rom Folder: `INTELLIVISION`
- Extensions: `.bin` `.int` `.zip` `.7z`
- Bios: `exec.bin`, `grom.bin`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Microsoft - MS-DOS**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292649-170f9e97-c656-4321-bbcb-e4a9a3bc9391.png" align="right" width="120">

- Alias: *Microsoft DOS*
- Emulator: **lr-dosbox\_pure**
- Rom Folder: `DOS`
- Extensions: `.zip` `.dosz` `.exe` `.com` `.bat` `.iso` `.bin/.cue` `.ins` `.img` `.ima` `.vhd` `.jrc` `.tc` `.m3u` `.m3u8` `.conf`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **NEC - PC Engine SuperGrafx**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292668-4aa840eb-2005-45b7-bd0d-66265398ee61.png" align="right" width="180">

- Alias: *SuperGrafx*
- Emulator: **lr-mednafen-supergrafx**
- Rom Folder: `SFX`
- Extensions: `.pce` `.sgx` `.bin/.cue` `.ccd` `.chd` `.zip` `.7z`
- Bios: `syscard3.pce`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### NEC - PC-8000 & PC-8800 series ⚠

<table><td><br/>

- Emulator: quasi88
- Rom Folder: `PC88`
- Extensions: `.d88` `.fdi` `.hdi` `.zip`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### NEC - PC-98 ⚠

<table><td><br/>

- Emulator: lr-nekop2
- Rom Folder: `PC98`
- Extensions: `.d98` `.fdi` `.hdi` `.zip`  
  (see link below for complete list of supported extensions)
- Bios: See the following link for details regarding the required bios files (and core configuration). [https://docs.libretro.com/library/neko_project_ii_kai/#bios](https://docs.libretro.com/library/neko_project_ii_kai/#bios)
- IMPORTANT: Contrary to the link, the Bios files must be placed in `BIOS/np2` NOT in `BIOS/np2kai`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### NEC - PC-FX ⚠

<table><td><br/>

- Emulator: lr-mednafen-pcfx
- Rom Folder: `PCFX`
- Extensions: `.chd` `.zip` `.bin/.cue` `.ccd` `.toc`
- Bios: `pcfx.rom`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **NEC - TurboGrafx-16**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292695-08c9ac3c-b206-4ea5-aaba-c60683d4b4a0.png" align="right" width="90">

- Alias: *PC Engine*
- Emulator: **lr-mednafen-pce-fast**
- Rom Folder: `PCE`
- Extensions: `.pce` `.chd` `.zip` `.7z` `.ccd` `.iso` `.img` `.bin/.cue`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

### **Nintendo 64**

<table><td><br/>

<img src="https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/Icons/Default/Logos/N64.png" align="right" width="240">

- Alias: *N64*
- Emulator: **lr-paralleln64**, lr-mupen64plus, Mupen64Plus (glide64mk2 & Rice)
- Rom Folder: `N64`
- Extensions: `.zip` `.7z` `.n64` `.z64` `.v64`
- Bios: None

> **Notes**  
> [N64 Game Compatibility List](https://docs.google.com/spreadsheets/d/19Q8hlohoAv1tmU7egPgluUMTvC9Bn1ypywFfA8kh9n4/edit?gid=0) by [2Bane](https://github.com/cizia64/CrossMix-OS/issues/62)


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo Entertainment System (NES)**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292739-d197122a-65b4-4946-b5b2-0b28fde498fc.png" align="right" width="240">

- Alias: *Famicom*
- Emulator: **lr-fceumm**, lr-nestopia, lr-quicknes, lr-mesen
- Rom Folder: `FC`
- Extensions: `.nes` `.zip` `.7z`
- Bios: None
> **Notes**  
> Roms must contain headers or they will not function. For an explanation of headers and why they are important, see this [comment](https://github.com/OpenEmu/OpenEmu/issues/4049#issuecomment-560232690)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Super Nintendo Entertainment System (SNES)**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292752-1876f4d6-62bb-40d2-afea-e7bdfd64f1f1.png" align="right" width="240">

- Alias: *Super Nintendo*, *Super Famicom* (SFC)
- Emulator: **lr-snes9x**, lr-snes9x2002, lr-snes9x2005, lr-snes9x2010, lr-mednafen-supafaust, lr-chimerasnes
- Rom Folder: `SFC`
- Extensions: `.sfc` `.smc` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Virtual Boy**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292767-6d3f308b-4c47-4582-b30f-7bb932ebfc85.png" align="right" width="240">

- Emulator: **lr-mednafen-vb**
- Rom Folder: `VB`
- Extensions: `.vb` `.vboy` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Panasonic - 3DO Interactive Multiplayer ⚠

<table><td><br/>

- Alias: *3DO System*, *3DO*
- Emulator: **lr-opera**
- Rom Folder: `PANASONIC`
- Extensions: `.iso` `.chd` `.bin/.cue`
- Bios: `panafz1.bin` or `panafz10.bin` or `panafz10-norsa.bin` or `panafz10e-anvil.bin` or `panafz10e-anvil-norsa.bin` or `panafz1j.bin` or `panafz1j-norsa.bin` or `goldstar.bin` or `sanyotry.bin` or `3do_arcade_saot.bin`  
  See [this link](https://docs.libretro.com/library/opera/#bios) for more details.
> **Notes**  
> This will never run full speed!

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Philips Videopac+ G7400**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190532381-8df47ac6-7f5c-4a70-b943-a4c87e485e82.png" align="right" width="240">

- Emulator: **lr-o2em**
- Rom Folder: `VIDEOPAC`
- Extensions: `.bin` `.zip` `.7z`
- Bios: `o2rom.bin`, `g7400.bin` (maybe, `c52.bin` and `jopac.bin`)

> **Notes**  
> Games made for 7000 and 7200 machines require bios files.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega Genesis**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292779-d226f97d-0e91-4f55-b602-6d95144c7180.png" align="right" width="240">

- Alias: *Mega Drive*
- Emulator: **lr-picodrive**, lr-genesis\_plus\_gx
- Rom Folder: `MD`
- Extensions: `.68k` `.mdx` `.md` `.sgd` `.smd` `.gen` `.bin` `.zip` `.7z`
- Bios: `bios_MD.bin` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega - Master System**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292790-f4742672-c1b9-483d-8ae8-01ff9288c739.png" align="right" width="240">

- Emulator: **lr-picodrive**
- Rom Folder: `MS`
- Extensions: `.7z` `.bin` `.sms` `.zip` (must be lowercase)
- Bios: `bios_E.sms` (optional), `bios_U.sms` (optional), `bios_J.sms` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega - SG 1000**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190533057-937cc002-dfe9-44bc-a8e8-7da8fe46fe12.png" align="right" width="240">


- Emulator: **lr-genesis-plus-gx**
- Rom Folder: `SG1000`
- Extensions: `.sms` `.gg` `.sg` `.mv` `.bin` `.rom` (must be lowercase)
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Sharp X1 ⚠

<table><td><br/>

- Emulator: lr-x1
- Rom Folder: `X1`
- Extensions: `.dx1` `.zip` `.2d` `.2hd` `.tfd` `.d88` `.88d` `.hdm` `.xdf` `.dup` `.cmd`
- Bios: `IPLROM.X1`, `IPLROM.X1T` (need to be placed in a folder named `xmil` within the `BIOS` folder)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Sharp X68000 ⚠

<table><td><br/>

- Emulator: lr-px68k
- Rom Folder: `X68000`
- Extensions: `.dim` `.m3u`
- Bios: `iplrom.dat`, `cgrom.dat`, `iplrom30.dat` (optional), `iplromco.dat` (optional), `iplromxv.dat` (optional) (need to be placed in a folder named `keropi` within the `BIOS` folder)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sinclair - ZX Spectrum**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292803-9a311ecd-c000-4bc9-9c1b-8770ef076a32.png" align="right" width="240">

- Emulator: **lr-fuse**
- Rom Folder: `ZXS`
- Extensions: `.sna` `.szx` `.z80` `.tap` `.tzx` `.gz` `.udi` `.mgt` `.img` `.trd` `.scl` `.dsk`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **SNK - Neo Geo**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292808-3addb46b-9939-4461-bc17-c7323911900f.png" align="right" width="220">

- Emulator: **lr-fbneo**, lr-fbalpha2012-neogeo, lr-geolith
- Required ROM Version: `"FBA Arcade Set v0.2.97.29 for FBA 2012 libretro"` (search with quotes for exact match)
- Alternative ROM Pack: `"Neo-Geo Rom Collection By Ghostware"` (search with quotes for exact match)
- Rom Folder: `NEOGEO`
- Extensions: `.zip` (must be lowercase)
- Bios: `neogeo.zip`

> **Notes**
> 
> - UniBIOS can be used but v4.0 can lead to missing or corrupted audio when used with save states. Earlier UniBIOS version are OK. 
> - Because Neo Geo roms can come in different formats (split or non-merged), it's recommended to keep the 'neogeo.zip' bios in both the `/BIOS` folder and the `/Roms/NEOGEO` folder to ensure best compatibility.
> - For best game compatibility, seek out the recommended romset above. Alternative romsets for Final Burn cores may be largely compatible (i.e. v0.2.97.24, v0.2.97.39, v0.2.97.40, v0.2.97.44).
> 
> Check out the [NeoGeo overview video](https://www.youtube.com/watch?v=CGKX6yPG2nE) by *RetroBreeze*.


> **Geolith / GnGeo**
> 
> The GnGeo is an AES/MVS Neo Geo emulator (without NG-CD support) based of MAME ROMsets.
> This emulator natively supported GNO files.
> The reason why this release of gngeo is useful is because of loading times. Tested a few big games like kof2000 and found that it took just a few seconds instead of 45 seconds. 
> The framerate is also very good.
> CrossMix will automatically choose GnGeo core when you select a .geo rom file.
> For more information information about GnGeo compatibility list : [TriForceX/MiyooCFW](https://github.com/TriForceX/MiyooCFW/discussions/369)



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **SNK - Neo Geo CD**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190532551-7b1c2f3e-9d48-4dd9-8ccb-2b10cfb6ce26.png" align="right" width="240">

- Emulator: **lr-neocd**
- Rom Folder: `NEOCD`
- Extensions: `.bin/.cue` `.chd` `.m3u`
- Bios: (`000-lo.lo` or `ng-lo.rom`) and (`neocd_f.rom` or `neocd.bin` or `uni-bioscd.rom`) placed in a folder named neocd within the bios folder

> **Notes**  
> UniBIOS can be used but v4.0 can lead to missing or corrupted audio when used with save states. Earlier UniBIOS version are OK.  
> Because Neo Geo roms can come in different formats (split or non-merged), it's recommended to keep the 'neogeo.zip' bios in both the `/BIOS` folder and the `/Roms/NEOGEO` folder to ensure best compatibility.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sony - PlayStation**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292823-4d971dd0-9c8a-4c99-a132-db16416e352a.png" align="right" width="240">

- Alias: *PS*, *PS1*, *PSX*
- Emulator: **lr-pcsx-rearmed**, lr-duckstation, lr-swanstation
- Recommended Romset: `"files for CHD-PSX-USA"`
- Rom Folder: `PS`
- Extensions: `.chd` `.pbp` `.bin/.cue` `.img` `.mdf` `.toc` `.cbn` `.m3u` `.ccd` (must be lowercase)
- Bios: `PSXONPSP660.bin`, `scph101.bin`, `scph7001.bin`, `scph5501.bin`, `scph1001.bin`

> **Important:**  
> Roms in `.bin` format _must_ have accompanying `.cue` files or they will not be displayed.  
> CrossMix can generate `.cue` files automatically (`System Tools` > `TOOLS` > `CUE - Generator`).  
> Alternatively, you can create `.cue` files using a free online tool such as [cue-maker](https://www.duckstation.org/cue-maker/).  

> All Bios files are 512kb in size and are case sensitive, they must be named _exactly_ as shown above.  
> Using the `PSXONPSP660.bin` bios is recommended for best compatibility.  
> If you experience issues loading games, you can use [md5 checker](http://getmd5checker.com/) to verify your bios files against the md5sum provided in the [official core documentation](https://docs.libretro.com/library/pcsx_rearmed/).

> **Notes**  
> Rewind and Fast Forward capability should be disabled while playing PSX as performance may suffer greatly. 
> PAL/EUR games run at 50fps, NTSC/USA/JP games run at 60fps. This is by design and as per original hardware.   
> Some titles (e.g. Looney Tunes Sheep Rider, Jedi Power Battles, and 2xtreme/espn extreme games) need to have `SMC Checks` disabled or games will eventually slow down and crash. Go to RetroArch Quick Menu (<kbd>MENU</kbd>+<kbd>SELECT</kbd> while in-game), select `Options` and toggle on `(Speed Hack) Disable SMC Checks`.  
>  
> Check out the [PlayStation overview video](https://www.youtube.com/watch?v=5DdSP1KxzSE) by *RetroBreeze*.  


![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Uzebox ⚠

<table><td><br/>

- Emulator: lr-uzem
- Rom Folder: `UZEBOX`
- Extensions: `.uze`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


<p align="right"><sup><a href="#page-top">Back to top</a></sup></p>

## Handheld Systems

![Handhelds](https://user-images.githubusercontent.com/98862735/177056405-7ccd6fb5-0a49-4ec8-b8da-5dcb280c17f4.png)

### **Atari Lynx**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292836-164db9f8-4685-4366-9f5c-b075cf913abf.png" align="right" width="240">

- Emulator: **lr-handy**
- Rom Folder: `LYNX`
- Extensions: `.lnx` `.zip`
- Bios: `lynxboot.img`
> **Notes**  
> Roms must contain headers or they will not function. For an explanation of headers and why they are important, see this [comment](https://github.com/OpenEmu/OpenEmu/issues/4049#issuecomment-560232690)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Bandai - WonderSwan / Color**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190534777-2a54de18-75ac-47c6-8b91-e6659c07fbda.png" align="right" width="160">

- Emulator: **lr-mednafen-wswan**
- Rom Folder: `WS`
- Extensions: `.ws` `.pc2` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Game & Watch**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190534852-ebac7553-d1a2-46e2-9d43-44a347da82be.png" align="right" width="140">


- Emulator: **lr-gw**
- Rom Folder: `GW`
- Extensions: `.mgw` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Game Boy**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292860-7a8d651b-77f7-4b91-bc63-528cdf8580e8.png" align="right" width="240">

- Emulator: **lr-gambatte**, lr-mgba, lr-gearboy, lr-tgbdual
- Rom Folder: `GB`
- Extensions: `.gb` `.gbc` `.dmg` `.zip` `.7z`
- Bios: `gb_bios.bin` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Game Boy Advance**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292863-3858a9b9-b26b-418f-9256-7ed41d3dcee6.png" align="right" width="320">

- Emulator: **lr-mgba**, lr-gpsp, lr-vba\_next, lr-vbam, lr-meteor,
- Rom Folder: `GBA`
- Extensions: `.bin` `.gba` `.zip` `.7z`
- Bios: `gba_bios.bin` (required for lr-gpsp, optional for other cores), `gb_bios.bin` (optional), `gbc_bios.bin` (optional), `sgb_bios.bin` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Game Boy Color**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292875-63b0a423-1268-46c3-87ed-d5829fffe9df.png" align="right" width="320">

- Emulator: **lr-gambatte**, lr-mgba, lr-gearboy, lr-tgbdual
- Rom Folder: `GBC`
- Extensions: `.gb` `.gbc` `.dmg` `.zip` `.7z`
- Bios: `gbc_bios.bin` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Pokemon Mini**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190536785-400df06d-2928-461d-8c90-870b5eebc0d0.png" align="right" width="240">

- Emulator: **lr-pokemini**
- Rom Folder: `POKE`
- Extensions: `.min` `.zip`
- Bios: `bios.min` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega - Game Gear**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292895-f3f44133-c028-4bbf-804e-9c2a9383cb68.png" align="right" width="240">

- Emulator: **lr-genesis-plus-gx**,
- Rom Folder: `GG`
- Extensions: `.bin` `.gg` `.zip` `.7z`
- Bios: `bios.gg` (optional)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **SNK - Neo Geo Pocket / Color**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292915-121919d6-665e-499c-a3e8-451e31d1f54d.png" align="right" width="240">

- Emulator: **lr-mednafen-ngp**
- Rom Folder: `NGP`
- Extensions: `.ngp` `.ngc` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Welback Holdings - Mega Duck WG-108**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190534953-dbf5704a-1991-4739-9edf-52ae71ece118.png" align="right" width="140">

- Alias: *Cougar Boy*
- Emulator: **lr-sameduck**
- Rom Folder: `MEGADUCK`
- Extensions: `.bin` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Watara Supervision**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190535299-423aae6f-7af9-4418-ab13-82881b3c2996.png" align="right" width="240">


- Alias: *QuickShot Supervision*
- Emulator: **lr-potator**
- Rom Folder: `SUPERVISION`
- Extensions: `.sv` `.bin` `.zip` `.7z`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


<p align="right"><sup><a href="#page-top">Back to top</a></sup></p>

## Add-ons and Peripherals

![ADD-ONS-PERIPHERALS](https://user-images.githubusercontent.com/98862735/188319678-b0e38782-ecff-4ac0-b9e8-3ed025c59d1d.png)

### **Bandai - SuFami Turbo**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292933-ef785db5-487f-4a04-9f2a-2c411c080947.png" align="right" width="240">

- Emulator: **lr-snes9x**
- Rom Folder: `SUFAMI`
- Extensions: `.smc` `.zip` `.7z`
- Bios: `STBIOS.bin`

> **Notes**  
> For multi-cart Sufami Turbo games, you must first run each game individually to create sram files for them. Then the multi-link will function correctly. See Libretro’s documentation for more info.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### Dreamcast - VMU ⚠

<table><td><br/>

- Alias: *Visual Memory Unit*, *Visual Memory System* (VMS)
- Emulator: lr-vemulator
- Rom Folder: `VMU`
- Extensions: `.vms` `.bin`
- Bios: None
> **Notes** (Credit: dwmccoy)  
> A pixelated screen displays on launch. Open Retroarch (<kbd>MENU</kbd>+<kbd>SELECT</kbd>) and choose `Close Content`. Now select `History` and load the game file you just closed. Choose Run. The game should now display correctly but plays too fast. To fix this go back into Retroarch and set `Automatic Frame Delay` to ON in the Latency Menu.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **NEC - TurboGrafx CD**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190537560-2028c37f-3631-49fd-93c4-c83ea088fad7.png" align="right" width="240">

- Alias: *PC Engine CD*
- Emulator: **lr-mednafen-pce-fast**
- Rom Folder: `PCECD`
- Extensions: `.pce` `.chd` `.ccd` `.iso` `.img` `.bin/.cue`
- Bios: `syscard3.pce`

> **Notes:**  
> This core does not support compressed files (`.zip` or `.7z`), if you find your games are stuck   
> at a `JUST A MOMENT...` loading screen, ensure that you roms (and bios files) are not zipped.   
> For more information relating to this core please review the [official core documentation](https://docs.libretro.com/library/beetle_pce_fast/).   

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Family Computer Disk System**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/98862735/190536969-513ff538-d926-4046-9d79-1754236190f8.png" align="right" width="240">

- Alias: *Famicom Disk System*
- Emulator: **lr-fceumm**
- Rom Folder: `FDS`
- Extensions: `.nes` `.unif` `.unf` `.fds` `.zip` `.7z`
- Bios: `disksys.rom`
> **Notes**  
> Roms must contain headers or they will not function. For an explanation of headers and why they are important, see this [comment](https://github.com/OpenEmu/OpenEmu/issues/4049#issuecomment-560232690)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Satellaview**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292961-e4237efb-a26b-45a9-9db0-ea663d86d7a3.png" align="right" width="240">

- Emulator: **lr-snes9x**
- Rom Folder: `SATELLAVIEW`
- Extensions: `.bs` `.sfc` `.smc` `.zip` `.7z`
- Bios: `BS-X.bin`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Nintendo - Super Game Boy**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292984-db24944a-ea67-45ab-a032-72a7dedd3f08.png" align="right" width="240">

- Emulator: **lr-mgba**
- Rom Folder: `SGB`
- Extensions: `.gb` `.gbc` `.dmg` `.zip` `.7z`
- Bios: `sgb_bios.bin`

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega - 32X**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188292997-5f882455-f6b0-448d-9223-330149de4120.png" align="right" width="240">

- Alias: *Super 32X*, *Genesis 32X*, *Mega 32X*, *Mega Drive 32X*
- Emulator: **lr-picodrive**
- Rom Folder: `THIRTYTWOX`
- Extensions: `.32x` `.7z` `.bin` `.md` `.smd` `.zip`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Sega CD**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188293014-3e96ba89-328f-4022-bd7e-31c09d613f90.png" align="right" width="240">

- Alias: *Mega-CD*
- Emulator: **lr-picodrive**, lr-genesis\_plus\_gx
- Rom Folder: `SEGACD`
- Extensions: `.chd` `.bin/.cue` `.iso`
- Bios: `bios_CD_U.bin`, `bios_CD_E.bin`, `bios_CD_J.bin`

> **Notes**  
> You can find a video tutorial by RetroBreeze [here](https://www.youtube.com/watch?v=mSuJHu43LB0)  
> Review the [official core documentation](https://docs.libretro.com/library/picodrive/) for more information about this emulator.  

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


<p align="right"><sup><a href="#page-top">Back to top</a></sup></p>

## Miscellaneous

![Miscellaneous](https://user-images.githubusercontent.com/98862735/188297284-06920728-6a26-414f-832c-2a8f196576e4.png)

### **ASCII Corporation / Microsoft - MSX**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188293033-01d4c7e1-cf05-408a-8f2d-a29497c07064.png" align="right" width="240">

- Alias: *MSX2*
- Emulator: **lr-bluemsx**
- Rom Folder: `MSX`
- Extensions: `.cas` `.dsk` `.mx1` `.mx2` `.rom` `.zip` `.7z`

> **Notes**  
> The blueMSX core requires the `Databases` and `Machines` folders from a full installation of blueMSX ([more info here](https://docs.libretro.com/library/bluemsx/#bios)) to be placed inside the `BIOS` folder.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### EasyRPG ⚠

<table><td><br/>

- Emulator: lr-easyrpg
- Rom Folder: `EASYRPG`
- Extensions: `.easyrpg`
- Bios: None
> **Notes**  
> Games must have a `RPG_RT.ini` and `RPG_RT.ldb` inside their respective folders.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### OpenBOR ⚠

<table><td><br/>

- Emulator: OpenBOR Standalone
- Rom Folder: `OPENBOR`
- Extensions: `.pak`
- Bios: None

> **Notes:**  
> Larger game paks (i.e. Marvel Infinity) may take 2-3 minutes to load, and up to a minute to close, be patient.   
> Save states are not currently supported but in game saving and loading works well.  

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **Pico-8**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188293050-691f7376-544e-4275-a612-bb042576dbe3.png" align="right" width="240">

- Emulator: **lr-fake08**
- Rom Folder: `PICO`
- Extensions: `.p8` `.png`
- Bios: None

How to use Splore from PICO-8 Wrapper on CrossMix-OS :
- To use Pico-8 Wrapper and Splore you need official purchased PICO-8 binaries ([details here](https://github.com/cizia64/CrossMix-OS/tree/main/Emus/PICO/PICO8_Wrapper))
- Go in emulators list, press Menu button and select "Edit"
- Select PICO-8 emulator in the checklist
- Then go in PICO-8 rom list and launch "° Run Splore"
- Done !

> **Notes**  
> - Many games will play fine, compatibility is not perfect but is improving.   
> - This emulator does not currently support in-game saves or save states.  
> - For multi-cart games (such as `POOM`), place all 'cart' game files in `Roms/PICO` (you may use subfolders, i.e. `Roms/PICO/POOM`) and launch the game from the first file (i.e. `poom_0.p8`).  
> - To download games from the [Lexaloffle BBS](https://www.lexaloffle.com/bbs/?cat=7#sub=2&mode=carts&orderby=featured), right-click the <img src="https://user-images.githubusercontent.com/98862735/190835494-ec611ceb-5ec1-4b96-924d-7ec969fc83e1.png"  align="center"  width="52"> 
button in the bottom left corner of the play window and choose ‘save link as’.  
> - Check out the [Pico-8 overview video](https://www.youtube.com/watch?v=ZGd5vmwnAPA) by *RetroBreeze*.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>


### **ScummVM**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188293068-a2814bb4-6c1a-4097-98a7-5a3a8e3af279.png" align="right" width="240">

- Emulator: **lr-scummvm**
- Rom Folder: `SCUMMVM`
- Extensions: `.scummvm`


> How to use ScummVM on CrossMix-OS :
> -----------------------------------
> - Add each game in a separate directory under "Roms/SCUMMVM/GAMES" (the name of the directory will be the name of the game in MainUI)
> - Go in emulators list, press Menu button and select "Edit"
> - Select ScummVM emulator in the checklist
> - Then go in ScummVM rom list and launch "° Run ScummVM"
> - In the ScummVM interface, select "Add Game..." -> "Mass Add"
> - Quit ScummVM (avoid Select + Start which triggers some retroarch crashs)
> - Launch "° Import ScummVM Games" -> your shortcuts are automatically created in MainUI
> - Done ! 

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

### **TIC-80**

<table><td><br/>

<img src="https://user-images.githubusercontent.com/44569252/188293085-b0a1c5a9-ee58-4334-ae39-dfc128d9a9da.png" align="right" width="90">

- Emulator: **lr-tic80**
- Rom Folder: `TIC`
- Extensions: `.tic`
- Bios: None

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)
</td></table>

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

| Previous: [[Installation]] | <sup><a href="#page-top">Back to top</a></sup> | Next up: [[PortMaster]] |
| -------------------------- | ---------------------------------------------- | ----------------------- |

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;
