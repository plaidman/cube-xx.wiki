1. write muos to sd1
    - raspberry pi imager
2. adjust sd1 files
    - setup wifi profiles
    - delete cheat zip files from archive
    - extract retroarch cheats to muos/retroarch/cheats folder
        - https://buildbot.libretro.com/assets/frontend/
3. format sd2 exfat
4. boot image
5. migrate to sd2
6. connect to wifi
7. update portmaster app
    - set to beta
    - download games
8. shut down and eject sd2
9. install theme and music
10. install roms and portmaster gamefiles
    - pico8/Splore.p8
    - https://muos.dev/systems/misc/scummvm
11. install bios
    - psx: `PSXONPSP660.bin`
    - sega cd: `bios_CD_*.bin`
    - genesis: `sk`, `sk2chip`, `areplay`, `ggenie`
    - dreamcast: `dc/*`
    - pc engine cd: `syscard3.pce`
    - pico8: `pico8/pico8_64`, `pico8/pico8.dat`