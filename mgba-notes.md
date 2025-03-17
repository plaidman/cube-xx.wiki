### test candidates
- testing goodboy galaxy to see if speed issues exist. test normal gameplay and the amount of fast forward I can achieve.
- testing minish cap to see if the main menu gets stuck.

### test conditions
- using default governor
- rewind enabled
- core color correction
- handheld grid shader.

### hypothesis
wondering if I can transfer cores from other CFWs, or if the issue exists with all cores, it may be a RA issue, possibly fixable with RA settings. current theory is the fake bios or pipewire audio driver might be causing the issues. those are the current differences between pixie and banana

### results

- opt 1 = rocknix 1.20 alsathread, no bios, vsync on, audio sync on, threaded video on
- opt 2 = knulli 1.19 alsathread, no bios
- opt 3 = banana 1.19 alsathread, no bios
- opt 4 = pixie 1.20 pw/fake bios (defaults)
- opt 5 = pixie 1.20 pw/real bios
- opt 6 = pixie 1.20 pw/no bios
- opt 7 = pixie 1.20 alsathread/fake bios
- opt 8 = pixie 1.20 alsathread/real bios
- opt 9 = pixie 1.20 alsathread/no bios
- ✅ = gbg runs full speed with room for fast forward, and zelda doesn't freeze

|core   |version|opt 1|opt 2|opt 3|opt 4|opt 5|opt 6|opt 7|opt 8|opt 9|
|-------|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|rocknix|7813bca|✅|     |     |     |     |     |     |     |     |
|knulli |0.11.0 |     |     |     |     |     |     |     |     |     |
|banana |       |     |     |     |     |     |     |     |     |     |
|pixie  |       |     |     |     |     |     |     |     |     |     |
