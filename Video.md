# Video

![Video](images/screenshots/video.jpg)

Makes a short video. Two kinds of models do it (Models → Recommended):

- **LTX-2.3** (MLX runtime): a video **with sound**, from the prompt alone or from a start picture. Gemma 3 12B reads
  the prompt; it is a helper model of 8.1 GB, downloaded once with the button next to Generate (or on the Models page).
  On a Mac mini M4 with 16 GB a two-second clip at 896 × 512 took about 5 minutes, a five-second clip about 10; it
  needed 8 to 9.6 GB.
- **LTX-2.5** (MLX runtime): the newer LTX, also with sound, from the prompt or a start picture, up to 720p. Its text
  encoder (Gemma 4) comes in the package (30.2 GB), so there is no helper model; the package is gated: accept its
  licence on Hugging Face first, an access token is needed. On a Mac mini M4 with 16 GB a two-second clip took about
  5 minutes, a five-second clip 8 to 10, a 20-second clip 35 (768 × 512) to 52 minutes (704 × 704); it needed 9.1 to
  9.7 GB at every length. Licence: LTX-2.x Community License, free below USD 10 million yearly revenue.
- **Wan 2.2** (ComfyUI runtime): from a start picture, without sound. On an M2 with 24 GB a one-second clip at 480p
  took about 8 minutes, a five-second clip 110 minutes (Wan 2.2 14B, 4 steps); the engine held 7 to 10 GB.

- **Start picture**: the first frame; the video gets its proportions. Wan needs one, LTX-2.3 and LTX-2.5 also start from
  the prompt alone.
- **Prompt**: what happens, such as movement, camera, mood and, for LTX, the sound: *a red fox trots through
  fresh snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Length**: 1–5 seconds, with LTX-2.3 and LTX-2.5 up to 20 seconds (on a Mac mini M4 with 16 GB 10 s took about 15 minutes, 20 s about 35 at 768 × 512; LTX-2.5 at 704 × 704 about 21 and 52; the memory stays the same).
- **Automatic** (LTX-2.5 only, off by default): the model chooses the length from the description, at most the Mac's maximum (20 s); the slider rests meanwhile. In the test it chose 3.7 to 5.7 s for three prompts, about 8 to 11 minutes each.
- **Frame rate** (LTX-2.3, LTX-2.5): 24 or 30 fps.
- **Resolution**: 480p or 720p, with LTX-2.3 on a Mac from 24 GB also 1080p (LTX-2.5 up to 720p until it is measured on 24 GB; LTX-2.3 rounds the sides to steps of 64 px; on 16 GB 1080p needed all the memory and about an hour for 5 s).
- **With sound** (LTX-2.3, LTX-2.5): off makes the video without a sound track.
