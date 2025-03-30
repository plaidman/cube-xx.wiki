## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

## Balatro
1) unzip balatro.exe
2) globals.lua:217ish
    - self.TILESIZE = 70 --originally 20, scales up title page size
    - self.TILESCALE = 5.65 --originally 3.65 scales up title scales
    - self.FPS_CAP = 40 --originally 60, caps FPS for less heat and battery drain
    - self.TILE_W = self.F_MOBILE_UI and 11.5 or 21 -- many others users change this, do not change it, keep this default
    - self.TILE_H = self.F_MOBILE_UI and 20 or 11.5 -- many others users change this, do not change it, keep this default
    - self.CARD_W = 2.7*35/41 --originally 2.4, increases card size
    - self.CARD_H = 2.7*47/41 --originally 2.4, increases card size
    - self.COLLISION_BUFFER = 0.03 --originally 0.05, allows things to be tighter
3) game.lua:968ish
    - look for " self.FONTS = {"
    - change all `0.1` to `0.17`
    - change all `0.12` to `0.18`
4) zip everything back up and rename Balatro.exe

## Death Road to Canada
replace `deathroad/deathforth/events/exterior/region/canada-crossing-region.df` with [this file](https://discord.com/channels/1122861252088172575/1351556611520594084/1355286895688548474) to help with the final level lagging.

## Ship of Harkinian 2
in 2ship2harkinian.json, in gSettings block add the following:

```
"AdvancedResolution": {
    "Enabled": 1,
    "AspectRatioX": 4.0,
    "AspectRatioY": 3.0
},
```

## Sonic CD
in settings.ini

```
GameType=1        # origins plus
FullScreen=false  # remove repeated framebuffer
ScalingMode=3     # bilinear scaling
```