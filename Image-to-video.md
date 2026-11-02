# Image to video

![Image to video](images/screenshots/video.jpg)

Turns a picture into a short video. It needs the ComfyUI runtime and a Wan 2.2 model (Models → Recommended).

- **Start picture**: the first frame. The video gets its proportions.
- **Prompt**: what happens, such as movement, camera and mood: *the astronaut slowly waters the plants, gentle
  camera push in*.
- **Length**: 1–5 seconds.
- **Resolution**: 480p or 720p.

Video takes much longer than pictures. On an M2 with 24 GB a one-second clip at 480p took about 8 minutes, a
five-second clip 110 minutes (Wan 2.2 14B, 4 steps); the engine held 7 to 10 GB.
