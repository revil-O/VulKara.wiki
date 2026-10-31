# Inpainting

![Inpainting](images/screenshots/inpaint.jpg)

Repaints one part of a picture and keeps the rest.

1. Choose the picture.
2. **Paint** over the part that is to change. **Erase** takes paint away. **Size** sets the brush (1–30 % of the
   shorter side of the picture). The arrow button undoes the last stroke, and the bin removes all paint.
3. Describe what should appear in the painted part, or leave the prompt empty to just remove something.
4. **Change** (default 100 %): lower values keep more of what is there.

Models that can inpaint are SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image and Fibo 2.0. Special inpainting models such as *SD 1.5
Inpainting* give the cleanest borders. Fibo 2.0 repaints the painted part as the prompt says (*a small red cabin*)
and ignores **Change**; outside the mask the picture stays pixel for pixel.
