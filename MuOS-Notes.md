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
- slowmotion doesn't work
    - fix: choose alsathread audio driver OR
    - fix: reduce slowmo speed to 3x OR
    - fix: increase audio latency to  64 < x <= 80
- governor settings don't apply correctly
    - `cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor` while running a game to see what profile is applied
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