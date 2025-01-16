1. write muos to sd1
    - raspberry pi imager
2. sd1 adjustments
    - copy wifi profile files
    - delete cheat zip files from archive
    - extract [retroarch cheats](https://buildbot.libretro.com/assets/frontend/) to muos/retroarch/cheats folder
3. format sd2 exfat
4. boot image (will take a few minutes)
5. migrate to sd2
6. connect to wifi
7. update portmaster app
    - set to beta
    - download games
8. shut down and setup files on sd2:
9. install theme and music
10. install roms and portmaster gamefiles
    - `Splore.p8` in pico-8 folder
    - .scummvm files: https://muos.dev/systems/misc/scummvm
11. install bios
    - psx: `PSXONPSP660.bin`
    - sega cd: `bios_CD_*.bin`
    - genesis: `sk`, `sk2chip`, `areplay`, `ggenie`
    - dreamcast: `dc/*`
    - pc engine cd: `syscard3.pce`
    - pico8: `pico8/pico8_64`, `pico8/pico8.dat`