### test different cores from different CFWs

|core|version|date|speed|
|----|-------|----|-----|
|knulli|pre-2.00-beta2-unknown|?|fast|
|duncan's bugfix|2.01 0daf92b5|oct 19th|fast|
|banana|2.01 09d3cb63|dec 23rd|slow|
|rocknix|2.02 bb4b7bc|dec 31st|fast|
|pixie|2.02 22122d3d|feb 12th|slow|

I switched out the `core.so` file and changed nothing else in retroarch between the core versions. On-screen fps meter shows 48fps in the Banana and Pixie versions, and 60 fps in all other versions, including Duncan's fix for banana. [Rocknix](https://github.com/ROCKNIX/distribution/tree/dev/packages/emulators/libretro/picodrive-lr) doesn't appear to be using any kind of weird flags or patches for their compilation. Off chance this is a case of multiple different regressions in code, but that's a stretch.

### check out the log files
The rocknix log file includes a line in the output that matches [this line in picodrive code](https://github.com/libretro/picodrive/blob/6123398dfe16ada8048f5ee5255e1a9e726edbf5/cpu/drc/cmn.c#L31), which has code to initialize the dynamic recompiler. From this I took a look at the different core options, and I found in the performance option, there is an entry for dynamic recompilers. This option doesn't exist in the banana nor pixie versions but it does exist in all three other cores. There should be a compilation option somewhere to include dynarec.

### missing compile flag for dynarec
It looks like [this line](https://github.com/irixxxx/picodrive/blob/master/Makefile#L107-L109) is what enables dynarec support for SH2. An ARCH variable should be populated by the [libretro makefile](https://github.com/irixxxx/picodrive/blob/master/Makefile.libretro#L72-L78) if a platform is set, but it looks like the [core repo](https://github.com/MustardOS/core/blob/main/core.json#L1179-L1189) (previously) didn't define one, thus compilation is falling back on some other ARCH, and not compiling with SH2 dynarec.

### conclusion
Antikk compiled with the platform option set. Test was successful!