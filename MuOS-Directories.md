## What happened to the Migrate to SD2 task in Task Toolkit?
This option was removed in pixie for a more flexible and customizable set of options found in `muos settings -> storage`. See the table below to get an idea of what each option controls.

### What should I migrate to SD2?
My recommendation is to migrate things that are modified often, or are difficult to set up on the device itself. I migrate bios, metadata catalogue, content collection, save games, screenshots, and network profiles. Your goals and uses may differ slightly.

### What are the different migration options?
|storage setting|directory|notes|
|---------------|---------|-----|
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
|user init scripts|`MUOS/init`|scripts that are executed when the device boots|

## How do Migratable Directories work?
The way MuOS works for these directories (see the table below) is:
- If the directory exists on SD2 (even if it's empty), MuOS will treat the contents of this directory as the source of truth, and ignore any files in the corresponding directory on SD1.
- Otherwise it will fall back to using the files in the SD1 directory.

### Migrate to SD2
In the `settings -> storage` menu, there are several directories that can be migrated from SD1 to SD2. This will create the directory on SD2, and copy any contents (if any) from SD1 to SD2. From that point forward, any changes to SD1 won't affect anything until the *directory* on SD2 is deleted. It is not enough to just delete the files. Migrating to SD2 can be a good option for backing up settings between MuOS upgrades, but there's also backup scripts in tasks, which will compress the files for faster transfer.

### Sync to SD1
If the directory already exists in SD2, the storage menu will give you the option to sync to SD1. This will copy any changes you made in SD2 to SD1. It won't *delete* anything from any folders, so if you want to switch over to using SD1 as the source of truth, you'll have to delete the folder from SD2 using something like Dingux Commander. Syncing to SD1 isn't necessary unless you're moving from a two-card setup to a single card, or if you're placing items back to SD1 after an upgrade.

## What are Union Directories?
Union directories are a bit different from Migratable directories. Instead of ignoring the contents of SD1, a union directory will combine the contents of SD1 and SD2. This will take files from `roms` and `ports` and allow you to see all files from both SD cards in the content explorer. If there are matching file names, SD2 will take precedence. `archive` and `backup` are technically not union directories - they work on a different mechanism - but you will still see the combined contents of both SD cards in the archive tool.

This document was adapted and [posted on the muos community forums](https://community.muos.dev/t/storage-migration-information/46).