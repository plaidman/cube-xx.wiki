## Port List
[port testing spreadsheet](https://docs.google.com/spreadsheets/d/1pGV1kEK63fzKit5SvMO25HkaVVO2JYJVZXYtZ518Am4)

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
in settings.ini

```
GameType=1        # origins plus
FullScreen=false  # remove repeated framebuffer
ScalingMode=3     # bilinear scaling
```