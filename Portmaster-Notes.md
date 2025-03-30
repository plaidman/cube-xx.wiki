## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

## Balatro
1) unzip balatro.exe
2) main.lua:81
    - `G.FPS_CAP = 40 -- G.FPS_CAP or 500`
3) globals.lua:217
    - `self.TILESIZE = 70 -- 20`
    - `self.TILESCALE = 5.65 -- 3.65`
    - `self.CARD_W = 2.7*35/41 -- 2.4*35/41`
    - `self.CARD_H = 2.7*47/41 -- 2.4*47/41`
    - `self.COLLISION_BUFFER = 0.03 -- 0.05`
4) game.lua:968 `self.FONTS = {}`
    - change all `FONTSCALE = 0.1` to `FONTSCALE = 0.17`
    - change all `FONTSCALE = 0.12` to `FONTSCALE = 0.18`
5) zip everything back up and rename Balatro.exe

## Death Road to Canada
replace `deathroad/deathforth/events/exterior/region/canada-crossing-region.df` with [this file](https://discord.com/channels/1122861252088172575/1351556611520594084/1355286895688548474) to help with the final level lagging.

## Render96 ex
for 1:1 aspect ratio, change hacksdl.720x720.conf, change `SIZE_H = 540` to `720`. This reduces FOV a little bit, but removes the janky black bar at the top of the screen.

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