## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

## Balatro
update Balatro.sh lines 66 and 67, change the source values with `.*`. This change is [PR'd here](https://github.com/PortsMaster/PortMaster-New/pull/1458/files).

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

## Sonic 3 AIR
Press L1/R1 to adjust aspect ratio. This may be fixable in the .sh file but there's a problem with the provided scripts and the game won't run for me to test.

## Sonic CD
in settings.ini

```
GameType=1        # origins plus
FullScreen=false  # remove repeated framebuffer
ScalingMode=3     # bilinear scaling
```