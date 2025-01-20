## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

## REminiscence
- Steam or GOG data files can be found in `Flashback_Data/StreamingAssets/data`, copy these files into the `ports/reminiscence/gamedata` folder.
- voice.vce file (optional) for voice acting in cutscenes should be placed in `ports/reminiscence/gamedata` folder.",
- Amiga audio files (optional) can be copied into the `ports/reminiscence/music` folder, but the files must be named `filename.mod` format. Some sources come with files named `mod.flashback-filename`, which will need to be renamed. e.g. `mod.flashback-chute -> chute.mod`

## Ship of Harkinian 2
in 2ship2harkinian.json, in gSettings block add the following:

```
"AdvancedResolution": {
    "Enabled": 1,
    "AspectRatioX": 4.0,
    "AspectRatioY": 3.0
},
```

## Sega CD
```
FullScreen=false  # remove repeated framebuffer
GameType=1        # origins plus
ScalingMode=3     # bilinear scaling
```