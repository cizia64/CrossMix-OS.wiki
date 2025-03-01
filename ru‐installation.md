<a name="page-top"></a>

![banner CrossMix](https://github.com/user-attachments/assets/00ecd69a-c928-4109-9f4f-873afcd2d8e4)


<p>&nbsp;</p>

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# Замечания о необходимой версии прошивки

<table align="center"><tr><td>
<img src="https://user-images.githubusercontent.com/44569252/189427507-27e87caf-2331-485c-a1f4-0f6b250712c8.png" width="40">
</td><td>

CrossMix-OS не требует обновления прошивки перед установкой: система предложит установить обновление, если это будет необходимо, просто следуйте инструкциям при первом запуске.

По умолчанию CrossMix-OS использует прошивку [1.0.4 hotfix 6 (20240413)](https://github.com/trimui/firmware_smartpro/releases/tag/v1.0.4-20230413-hotfix) (обновление перед установкой CrossMix не требуется), также поддерживается hotfix 9, но изменение загрузочного логотипа отключено.

</td></tr></table>


# **Чистая установка**
Отформатируйте вашу SD-карту в FAT32. (⚠ используйте оригинальную SD-карту от известного бренда, а не ту, что идет в комплекте с вашей консолью)

Подготовьте вашу SD-карту для установки CrossMix-OS:

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## Форматирование SD-карты в FAT32

### Windows


1. Используйте [fat32format](https://github.com/anzz1/DotUI-X/files/11605079/fat32format.zip)
2. Установите параметры
    - Диск  
        *Буква диска вашей SD-карты*
    - Allocation unit size 
        | Размер карты | Allocation unit size |
        |---|---|
        | < 128 GB | 512 |
        | < 256 GB | 1024 |
        | < 512 GB | 2048 |
        | < 1 TB | 4096 |
        | < 2 TB | 8192 |
    - Метка тома  
        `CrossMix`
    - Быстрое форматирование:  
        :heavy_check_mark: *Да* 
3. Нажмите "Начать" и подождите, пока процесс завершится.
Это может занять несколько минут в зависимости от размера и скорости карты и картридера.


---

### Mac OS

1. Подключите SD-карту к картридеру, затем подключите картридер к вашему Mac.  
2. Выберите "Программы" > "Утилиты" > "Дисковая утилита"  
3. В боковой панели выберите USB-накопитель, который вы хотите отформатировать в FAT32.  
4. Выберите "Стереть" на панели инструментов  
5. В выпадающем меню "Формат" выберите опцию "MS-DOS (FAT)".  
6. В выпадающем меню "Схема" (если оно доступно) выберите опцию "Master Boot Record".  
7. Нажмите "Стереть" и подождите, пока процесс завершится.  
   Это может занять несколько минут в зависимости от размера и скорости карты и картридера.

![image](https://github.com/OnionUI/Onion/assets/13628128/38c1eb17-3cfb-40ce-86a9-9f4a59b8f054)
![image](https://github.com/OnionUI/Onion/assets/13628128/8a82f6b8-ebaa-4cd7-89ca-76e71542a8ca)

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

## Установка CrossMix

- Скачайте [последнюю версию CrossMix-OS](https://github.com/cizia64/CrossMix-OS/releases/latest) (в разделе "assets", внизу страницы релиза найдите `CrossMix-OS_v1.x.x.zip`)
- Извлеките архив непосредственно на вашу SD-карту. Рекомендуется использовать приложение, такое как 7-zip (часто быстрее, чем Проводник). Использование картридера SD с USB 3.0 или USB-C может ускорить процесс копирования.
- Скопируйте ваши BIOS-файлы в папку `BIOS` (на стандартной SD-карте скопируйте их из папки `RetroArch/.retroarch/system` в папку `BIOS`)
- Скопируйте свои собственные ROM-файлы в папку `Roms`. Если вы хотите сохранить ROM-файлы с стандартной SD-карты, скопируйте содержимое каждой подпапки `Roms` с стандартной SD-карты одну за другой, так как пути к ROM-файлам могут отличаться от стандартных. Если вы не можете найти нужную папку или у вас есть сомнения, найдите правильный путь в [списке эмуляторов CrossMix](Emulators). *(Примеры изменений путей к ROM: PPSSPP -> PSP, OPERA -> PANASONIC, PICO8 -> PICO)*
- Вставьте вашу SD-карту в ваш TrimUI Smart Pro и запустите CrossMix-OS. *(первый запуск может занять немного больше времени, чем обычно, для настройки некоторых компонентов, таких как PortMaster)*
![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)

# **Для обновления с предыдущей версии CrossMix**
- Сначала выполните проверку диска на вашей SD-карте (так как существует много плохих SD-карт, всегда полезно проверить на ошибки с помощью [chkdsk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk?tabs=event-viewer#examples) на Windows, [fsck](https://doc.ubuntu-fr.org/dosfsck) на Linux или [Disk Utility](https://support.apple.com/en-us/102611) на Mac) (используйте оригинальную SD-карту от известного бренда, а не ту, что идет в комплекте с вашей консолью)
- Скопируйте архив "CrossMix-OS_v1.x.x.zip" (⚠ архив не извлекать ⚠) в корень SD-карты
- ⚠ Обновите файл crossmix_update.sh, расположенный в System/usr/trimui/scripts/, новой версией из архива "CrossMix-OS_v1.x.x.zip" или [отсюда](https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/System/usr/trimui/scripts/crossmix_update.sh)⚠.
- Если вы используете старую версию CrossMix (v1.0.0 или v1.1.0), то также обновите файл _FirmwareCheck.sh, расположенный в System/starts, новой версией из архива "CrossMix-OS_v1.x.x.zip" или [отсюда](https://raw.githubusercontent.com/cizia64/CrossMix-OS/main/System/starts/_FirmwareCheck.sh)⚠.
- При перезагрузке обновление будет установлено автоматически

# **Обновление с помощью приложения OTA**

CrossMix включает инструмент обновления OTA (Over-The-Air) для удобных обновлений прямо на вашем устройстве. Имейте в виду, что обновления CrossMix большие (около 2 ГБ), поэтому убедитесь, что ваше устройство полностью заряжено или подключено к источнику питания, а также расположено рядом с вашим Wi-Fi роутером.

Обратите внимание на примечания ниже относительно требуемого пространства и советов. Обновление OTA займет минимум 15 минут, но может занять значительно больше времени в зависимости от скорости вашего соединения (40 минут при скорости 0,8 МБ/с).

Различные проблемы могут вызвать сбой процесса обновления, такие как плохое интернет-соединение, слабый Wi-Fi сигнал, повреждение файловой системы SD-карты или низкое качество самой SD-карты... Поэтому, если вы столкнулись с трудностями при обновлении OTA, используйте ручные шаги выше для подготовки обновления с вашего компьютера.

---

> ### Примечания об обновлениях CrossMix:

> Если вы видите сообщение "CrossMix-OS update v.x.x.x найдено. Недостаточно места на внутреннем хранилище для обновления."
> Ваше внутреннее хранилище заполнено (это связано с прошивкой, а не с SD-картой), освободите место на rootFS / внутреннем хранилище и попробуйте снова.
> Эта проблема часто возникает после использования порта из PortMaster, который был плохо настроен, но это не единственное возможное объяснение.
> **Самый простой способ решить эту проблему — перепрошить вашу прошивку:**
> [Скачайте прошивку](https://github.com/trimui/firmware_smartpro/releases/download/v1.0.4-20230413-hotfix/trimui_tg5040_20240413_v1.0.4_hotfix6.7z), Скопируйте \`trimui\_tg5040.awimg\` в корень вашей SD-карты и загрузитесь, удерживая VOL-.
>  Если вы являетесь опытным пользователем, вы можете ввести эту команду через SSH:
```
    df -h > /mnt/SDCARD/diag.log
    echo ------------------------ >> /mnt/SDCARD/diag.log
    find / -size +10000k -not -path "/mnt/SDCARD/*" -not -path "/overlay/*" -exec ls -lh {} \; >> /mnt/SDCARD/diag.log   
    echo ------------------------ >> /mnt/SDCARD/diag.log
    ls -lh /usr/bin/poweroff >> /mnt/SDCARD/diag.log
```
> Этот файл журнала позволит вам увидеть, почему ваше внутреннее хранилище заполнено. Часто это связано с портом из PortMaster. Вы также можете вручную удалить самые большие файлы через SSH.
> Затем отправьте нам файл diag.log с вашей SD-карты (нам очень интересен этот файл, чтобы понять источник проблемы, мы могли бы исправить её автоматически, если это общая ошибка).

---

> Installing CrossMix requires a total of 7GB of free space on your SD card. If you don’t have enough space available, you can temporarily move your largest ROMs to your computer. Proceed with the update, and once you’ve confirmed that it was successful, you can delete the update archive and the backup to reclaim your free space.
> The decompression time is around 4 minutes with a good SD card (it can be longer depending the SD quality).
> 
> The following folders are not altered during the update: 
> ```
> - SDCARD/_Updates
> - SDCARD/Data
> - SDCARD/BIOS
> - SDCARD/Best
> - SDCARD/Imgs
> - SDCARD/Roms
> ```
> 
> The automatic update process will move your previous files in `SDCARD/_Updates` folder. You'll also find the migration log in this directory.
> 
> The saves/savestates from Retroarch, PPSSPP, Drastic are automatically copied from the backup to the new installation.
> 
> After an update, it is recommended to keep this `_Updates` folder for some time. Once you have spent some time on CrossMix and verified that all your saves and settings are functional, you can delete this `_update` directory to free up storage space on your SD card.

![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)


# **To migrate from an another OS version (Stock/Tomato)**

You can't just override the files to have a good result. Do not use the stock SD card (otherwise you'll have corruption of filesystem very often and loosing files). 
This procedure is to migrate to CrossMix on a guenuine SD card which is already used for another OS. The process is similar with a separate/dedicated SD card except that you copy the stock files from the initial SD card instead of "\_Mybackup" folder.


* Run a check disk on your SD card first (many SD card filesystem are already partially corrupted before installing so it's always a good idea to check for errors with scandisk or [chkdsk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk?tabs=event-viewer#examples) on Windows, [fsck](https://doc.ubuntu-fr.org/dosfsck) on linux or [Disk Utility](https://support.apple.com/en-us/102611) on Mac) 
* create a folder called "\_Mybackup" for example and put all your existing files/folders in it. You now have only one folders on your SD card.
* extract the CrossMix archive on your SD card root.
* copy your BIOS files into the BIOS folder (on stock SD card copy it from `/_Mybackup/RetroArch/.retroarch/system to BIOS folder` to `/BIOS`)
* move Roms folders **but don't import roms folders which are not coming from CrossMix** ! Some name are different: PPSSPP -> PSP , OPERA -> PANASONIC , PICO8 -> PICO (so for example copy the content of `_Mybackup/Roms/PPSSPP/*` in `Roms/PSP`, if you don't find the target folder or if you have any doubts, find the right path in [CrossMix emulator list](Emulators))
* Insert your SD card into your TrimUI Smart Pro and boot the console.
* Refresh roms

> **About saves and save states:**
> 
> * The save states made with the in game menu are contained in Roms folder, most of them should work directly except if the core is different: in this case the content folder will not have the same name.
> * if you really need some save and save states from Retroarch the paths have changed for a more clean organization. It's probably easier to make a save with the in game menu before migrate to CrossMix, otherwise the migration is manual: the base folder is the same (`RetroArch\.retroarch\saves` and `RetroArch\.retroarch\states`) but on CrossMix it is `RetroArch\.> retroarch\saves\**RomFolderName**\**Corename**` .
> 
> For example : `RetroArch\.retroarch\saves\001 Donkey Kong Land.srm` wil go into : `RetroArch\.retroarch\saves\GB\Gambatte`



![bar](https://github.com/user-attachments/assets/730a4dd6-5f33-4274-9959-b188f3013142)



&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

| Previous: [[Home]] |                                              <sup><a href="#page-top">Back to top</a></sup>                                                 | Next up: [[Emulators]]
|---------------------------|---------------------------|---------------------------|

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;


<p align="center"><sup><a href="#page-top">Back to top</a></sup></p>