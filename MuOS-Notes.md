## Settings
- general settings
    - device startup: resume
- customization
    - background music: global
    - content box art: fullscreen front
    - art alignment: middle right
- interface options
    - network: enabled
    - content name: remove `[]()`
- change default cores
    - dreamcast -> flycast
    - arcade -> fbneo
    - pico8 -> external
    - gba -> performance governor (this is default in test)
- apps
    - rgb controller: turn off controller leds
- tasks
    - remove dot files

## Migrate to SD2
What should I migrate to SD2?
|setting|directory|notes|
|-------|---------|-----|
|system bios|`MUOS/bios`|emulator files required to run certain emulators|
|metadata catalogue|`MUOS/info/catalogue`|boxart and splash screens|
|friendly name system|`MUOS/info/name`|change display name for files and folders|
|retroarch system|`MUOS/retroarch`|retroarch assets, cheats, overlays, shaders, etc|
|retroarch configs|`MUOS/info/config`|retroarch override settings|
|assigned core/governor system|`MUOS/info/core`|core and governor used to run games|
|content collection|`MUOS/info/collection`|which games have been added to which collections|
|history|`MUOS/info/history`|which games have been played recently|
|background music|`MUOS/music`|plays in muos menus|
|save games + save states|`MUOS/save`||
|screenshots|`MUOS/screenshot`||
|themes|`MUOS/theme`||
|catalogue packages|`MUOS/package/catalogue`|installable packs of boxart/splash/etc|
|retroarch config packages|`MUOS/package/config`|installable packs of retroarch overrides|
|languages|`MUOS/language`|muos frontend languages|
|network profiles|`MUOS/network`|for quick changing wifi access points|
|syncthing configs|`MUOS/syncthing`||
|user init scripts|`MUOS/init`|scripts that are run when the device boots|

## Playtime Tracker
- playtime json file: `MUOS/info/track/playtime_data.json`
- [website to visualize the data](https://joyrider3774.xyz/muosstats/)

## Awesome Apps
- [scrappy](https://github.com/gabrielfvale/scrappy/releases)
    - [folder boxart source](https://github.com/lehcimcramtrebor/es-theme-HEXA-HANDHELD) (hexa theme by lehcimcramtrebor)
    - [folder screenshot source](https://github.com/lipebello/es-theme-retrorama-ce) (retrorama theme by lipebello)
- [gplove](https://discord.com/channels/1152022492001603615/1294750255518187634)
- [spotify](https://discord.com/channels/1152022492001603615/1279117793488273552)
- [bluetooth](https://github.com/nvcuong1312/bltMuos/releases)
- [wifi hotspot](https://github.com/nvcuong1312/hotspotmuos/releases)
- [day/night mode](https://github.com/plaidman/cube-xx/raw/refs/heads/main/day-night/DayNightMode.zip)

## Pixie Fixes
- [gb(c) and ngp(c) default overlay settings are weird](https://discord.com/channels/1152022492001603615/1353059675905589428)
    - gbc: video settings -> scaling
        - aspect ratio: core provided
        - anchor bias Y: 0.00
    - ngpc: quick menu -> overlay: disabled
    - both: save core override afterward
    - this is fixed in test
- [slowmotion doesn't work](https://discord.com/channels/1152022492001603615/1352341863323144198)
    - fix: choose alsathread audio driver OR
    - fix: reduce slowmo speed to 3x OR
    - fix: increase audio latency to >= 80
- [wifi ip address doesn't update correctly when connecting to a different profile](https://discord.com/channels/1152022492001603615/1353015506751328328)
    - previous ip address shows
    - restarting the device shows the correct address
    - you can connect to the DHCP-given address if you know it offhand
- gba runs choppy
    - make sure your bios file matches md5 a860e8c0b6d573d191e4ec7db1b1e4f6. if not, delete it
    - change cpu governor to performance OR
    - use gpsp core
    - performance governor is set by default in test
- [governor settings don't apply correctly](https://discord.com/channels/1152022492001603615/1350524248363499520)
    - may be fixed in test
- fixed in the latest version
    - [picodrive 32x full speed](https://discord.com/channels/1152022492001603615/1320169812294504458/1351867381957394432)
    - [advance boxart configuration](https://discord.com/channels/1152022492001603615/1350327649414676520/1350461599181308065)
    - [search results disappearing](https://discord.com/channels/1152022492001603615/1350539423737184438/1350572119972511795)
    - [mgba running slow and minish cap menu issue](https://discord.com/channels/1152022492001603615/1351044704006963200/1351323689563455651)

## Interesting Files
- edit hotkeys
    - can change power off and reset
    - can add new hotkeys for day/night mode
    - can remove hotkeys for joycon leds
    - /opt/muos/device/(device or current)/control/hotkey.json
    - /opt/muos/script/mux/hotkey.sh