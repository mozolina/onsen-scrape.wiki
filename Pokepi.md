> [!NOTE]
> This page is still very WIP, information may be inaccurate or incomplete.

Data for the Pokepi is stored in `data/common/pokepi/`.

The Pokepi are added to a scene mainly via the file in `data/scene/ttsg.tts`, which is the scene setup script. `data/common/pokepi/ANIM.txt` is the main definitions file for all of the animations.

Each character has 3 files with different purposes:
* .pdc - dictionary of words with various attributes
* .tro - 3D models
* .trs - maps sounds to different actions (e.g. when Toro does clap02, N7.wav will play)

The files in `/data/ohanashi/osn/` define the position and size of the Pokepi in different scenes, as well as the position of lighting and the camera.