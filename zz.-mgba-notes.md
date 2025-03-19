### known facts
- pixie mgba with default settings has stuttering and [accuracy problems](https://discord.com/channels/1152022492001603615/1343201301760180336/1343205510572281877)
    - pixie uses pipewire and has open-source bios by default
- rocknix and knulli run mgba without issues
    - both use alsathread and no bios.
- banana runs mgba without issues
    - it uses alsathread and no bios
- using the core from banana in pixie still has issues

### test candidates
- testing goodboy galaxy to see if speed issues exist. test normal gameplay and the amount of fast forward I can achieve.
- testing minish cap to see if the main menu gets stuck.

### test conditions
- threaded video off
- using default governor
- rewind enabled
- core color correction
- handheld grid shader
- vsync on
- audio sync on

### hypothesis
- will modifying the bios make things run better in pixie?
- will modifying the audio driver make things run better in pixie?
- if neither of these work, will the cores from knulli or rocknix run better than pixie?

### results

- opt 1 = pipewire/normmatt bios (defaults)
- opt 2 = pipewire/real bios
- opt 3 = pipewire/no bios
- opt 4 = alsathread/normmatt bios
- opt 5 = alsathread/real bios
- opt 6 = alsathread/no bios
- first number is gbg fast forward speed
- O = zelda doesn't freeze, X = zelda freezes

|core   |version|opt 1|opt 2|opt 3|opt 4|opt 5|opt 6|
|-------|-------|-----|-----|-----|-----|-----|-----|
|rocknix|7813bca|     |     |     |     |     |     |
|knulli |0.11.0 |     |     |     |     |     |     |
|banana |b256448|65/X |     |     |     |     |     |
|pixie  |0f39405|65/X |105/O|105/O|65/X |105/O|105/O|

### conclusion
- normmatt open source bios appears to be causing these issues. removing it or using the real bios makes everything run great.
- changing the audio driver appears to have no effect
- no need to test other cores in pixie. it's not a compilation issue