## Retroarch Settings
- input
    - aux sensor input: off (tilt)
    - hotkeys:
        - hotkey enable: menu
        - menu (toggle): X
        - quit: start
        - show fps: Y
        - fast forward (toggle): remove (press y)
        - fast forward (hold): right stick right
        - slow motion (toggle): right stick down
        - rewind: right stick left
        - save state: R2 (right write)
        - load state: L2 (left load)
- user interface
    - appearance
        - linear filter: on
        - ticker text speed: 3.0
- saving
    - auto load/save state: on
- throttle settings
    - rewind support: on
    - rewind frames: 5
    - fast forward rate: 5x
    - slow motion rate: 3x
- latency settings
    - run ahead as allowed

## Shader Combinations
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

## Core Settings
- fceumm
    - overclock: 2x postrender
    - crop overscan where needed
- gambatte settings
    - internal palette: gb - pocket
    - color correction where needed
- mgba
    - color correction where needed
