### retroarch settings
- input
    - aux sensor input: off (tilt)
    - hotkeys:
        - hotkey enable: menu
        - menu (toggle): X
        - quit: start
        - fast forward (toggle): press y to remove
        - fast forward (hold): right stick right
        - slow motion (toggle): right stick down
        - rewind: right stick left
        - load state: L1
        - save state: L2
- user interface
    - mouse/touch support: off
    - appearance
        - linear filter: on
        - ticker text speed: 3.0
- saving
    - auto load/save state: on
- throttle settings
    - rewind support: on
    - rewind frames: 12
    - fast forward rate: 5x
    - slow motion rate: 3x
- latency settings
    - run ahead as allowed

### good shader combinations
- crt shader: crt -> fakelottes
    - shadowmask: 1
    - intensity: 0
    - maskDark: 0.7 or 0.8
    - warpx,y: 0
- noncrt blur: interpolation > bandlimit-pixel
    - smoothness: 1.5 (system resolution dependent)
- ntsc effects: sharp shimmerless -> sharp shimmerless
    - add blargg video filter in RA settings
- lcd shader: sharp shimmerless -> sharp shimmerless grid
    - opacity: .20

### core settings
- fceumm
    - overclock: 2x postrender
    - crop overscan where needed
- gambatte settings
    - internal palette: gb - pocket
    - color correction where needed
- mgba
    - color correction where needed
