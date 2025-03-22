## Settings
- general settings
    - background music: global
    - device startup: resume
- interface options
    - content box art: fullscreen front
    - art alignment: middle right
- change default cores
    - dreamcast -> flycast
    - arcade -> fbneo
    - pico8 -> external
- apps
    - rgb controller: turn off controller leds
- tasks
    - remove dot files

## Themes
- todo

## Apps
- [scrappy](https://github.com/gabrielfvale/scrappy/releases)
    - [folder boxart source](https://github.com/lehcimcramtrebor/es-theme-HEXA-HANDHELD) (hexa theme by lehcimcramtrebor)
    - [folder screenshot source](https://github.com/lipebello/es-theme-retrorama-ce) (retrorama theme by lipebello)
- [gplove](https://discord.com/channels/1152022492001603615/1294750255518187634)
- [spotify](https://discord.com/channels/1152022492001603615/1279117793488273552)
- [bluetooth](https://github.com/nvcuong1312/bltMuos/releases)
- [wifi hotspot](https://github.com/nvcuong1312/hotspotmuos/releases)
- [day/night mode](https://github.com/plaidman/cube-xx/raw/refs/heads/main/day-night/DayNightMode.zip)

## Pixie Fixes
- [picodrive 32x full speed](https://discord.com/channels/1152022492001603615/1320169812294504458/1351867381957394432)
- [advance boxart configuration](https://discord.com/channels/1152022492001603615/1350327649414676520/1350461599181308065)
- [search results disappearing](https://discord.com/channels/1152022492001603615/1350539423737184438/1350572119972511795)
- [mgba running slow and minish cap menu issue](https://discord.com/channels/1152022492001603615/1351044704006963200/1351323689563455651)
    - fix: delete or replace gba bios file
- slowmotion doesn't work
    - fix: choose alsathread audio driver OR
    - fix: reduce slowmo speed to 3x OR
    - fix: increase audio latency to  64 < x <= 80
- governor settings don't apply correctly
    - starting from history
    - resuming from sleep
    - no known fix yet
- wifi ip address doesn't update correctly when connecting to a different profile
    - previous ip address shows
    - restarting the device shows the correct address
    - you can connect to the DHCP-given address if you know it by heart

## Interesting Files
- edit hotkeys for power off and reset?
    - /opt/muos/device/(device or current)/control/hotkey.json