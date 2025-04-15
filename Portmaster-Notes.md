## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

## Crashlands
mess with main menu and in-game scaling settings to get bigger UI. setting does not get saved unfortunately

## Death Road to Canada
replace `deathroad/deathforth/events/exterior/region/canada-crossing-region.df` with [this file](https://discord.com/channels/1122861252088172575/1351556611520594084/1355286895688548474) to help with the final level lagging.

## Guns of Fury
might be stretched. comment [this line](https://github.com/JeodC/PortMaster-GunsOfFury/blob/main/gunsoffury/tools/patchscript#L87) to disable stretching. this technique might be applicable to other GMS stretched games.

## Isles of Sea and Sky
"open it up in utmt and tick the scale checkbox under general flags it'll go back to maintaining aspect" -jeod

## Mario 64 (render96ex)
for 1:1 aspect ratio, change hacksdl.720x720.conf, change `SIZE_H = 540` to `720`. This reduces FOV a little bit, but removes the janky black bar at the top of the screen.

## Nuclear Throne Mobile
- switch to windowed mode, turn off sideart, back to fullscreen
- switch controller icons to nintendo

## Ship of Harkinian 2
in 2ship2harkinian.json, in gSettings block add the following:

```
"AdvancedResolution": {
    "Enabled": 1,
    "AspectRatioX": 4.0,
    "AspectRatioY": 3.0
},
```

## Sonic 3 AIR
aspect ratio is controlled via a mod. turn on bilinear filtering in video menu.

## Sonic CD
in settings.ini

```
GameType=1        # origins plus
FullScreen=false  # remove repeated framebuffer
ScalingMode=3     # bilinear scaling
```