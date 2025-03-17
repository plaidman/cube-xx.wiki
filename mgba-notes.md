### test candidates
- testing goodboy galaxy to see if speed issues exist. test normal gameplay and the amount of fast forward I can achieve.
- testing minish cap to see if the main menu gets stuck. https://discord.com/channels/1152022492001603615/1343201301760180336/1343205510572281877

### test conditions
- threaded video off
- using default governor
- rewind enabled
- core color correction
- handheld grid shader
- vsync on
- audio sync on

### hypothesis
wondering if I can transfer cores from other CFWs, or if the issue exists with all cores, it may be a RA issue, possibly fixable with RA settings. current theory is the fake bios or pipewire audio driver might be causing the issues. those are the current differences between pixie and banana

### notes
rocknix: cores can go in /tmp/cores

### results

- opt 1 = pixie 1.20 pipewire/fake bios (defaults)
- opt 2 = pixie 1.20 pipewire/real bios
- opt 3 = pixie 1.20 pipewire/no bios
- opt 4 = pixie 1.20 alsathread/fake bios
- opt 5 = pixie 1.20 alsathread/real bios
- opt 6 = pixie 1.20 alsathread/no bios
- first number is gbg fast forward speed
- O = zelda doesn't freeze, X = zelda freezes

|core   |version|opt 1|opt 2|opt 3|opt 4|opt 5|opt 6|opt 7|opt 8|opt 9|
|-------|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|
|rocknix|7813bca|     |     |     |     |     |     |
|knulli |0.11.0 |     |     |     |     |     |     |
|banana |b256448|     |     |     |     |     |     |
|pixie  |0f39405|65/X |105/O|105/|     |     |     |
