### test different cores from different CFWs

|core|version|date|speed|
|----|-------|----|-----|
|knulli|pre-2.00-beta2-unknown|?|fast|
|duncan's bugfix|2.01 0daf92b5|oct 19th|fast|
|banana|2.01 09d3cb63|dec 23rd|slow|
|rocknix|2.02 bb4b7bc|dec 31st|fast|
|pixie|2.02 22122d3d|feb 12th|slow|

I switched out the `core.so` file and changed nothing else in retroarch between the core versions. On-screen fps meter shows 48fps in the banana and pixie versions, and 60 fps in all other versions, including Duncan's fix for banana. Did Duncan use different compilation flags for his version or was this pulled from muos beans? If so, did Beans use different compilation flags? [Rocknix](https://github.com/ROCKNIX/distribution/tree/dev/packages/emulators/libretro/picodrive-lr) doesn't appear to be using any kind of weird flags or patches for their compilation. Off chance this is a case of multiple different regressions in code, but that's a stretch.

### next questions
- is there a difference in retroarch log output?
- is there a difference in the core compilation flags?