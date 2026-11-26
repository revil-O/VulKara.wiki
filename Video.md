# Video

![Video](images/screenshots/video.jpg)

Makes a short video. Two kinds of models do it (Models → Recommended):

- **LTX-2.3** (MLX runtime): a video **with sound**, from the prompt alone or from a start picture. Gemma 3 12B reads
  the prompt; it is a helper model of 8.1 GB, downloaded once with the button next to Generate (or on the Models page).
  On a Mac mini M4 with 16 GB a two-second clip at 896 × 512 took about 5 minutes, a five-second clip about 10; it
  needed 8 to 9.6 GB.
- **Wan 2.2** (ComfyUI runtime): from a start picture, without sound. On an M2 with 24 GB a one-second clip at 480p
  took about 8 minutes, a five-second clip 110 minutes (Wan 2.2 14B, 4 steps); the engine held 7 to 10 GB.

- **Start picture**: the first frame; the video gets its proportions. Wan needs one, LTX-2.3 also starts from the
  prompt alone.
- **Prompt**: what happens, such as movement, camera, mood and, for LTX-2.3, the sound: *a red fox trots through
  fresh snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Length**: 1–5 seconds, with LTX-2.3 up to 20 seconds (on a Mac mini M4 with 16 GB 10 s took about 15 minutes, 20 s about 35; the memory stays the same).
- **Frame rate** (LTX-2.3): 24 or 30 fps.
- **Resolution**: 480p or 720p, with LTX-2.3 on a Mac from 24 GB also 1080p (LTX-2.3 rounds the sides to steps of 64 px; on 16 GB 1080p needed all the memory and about an hour for 5 s).
- **With sound** (LTX-2.3): off makes the video without a sound track.
