# Inpainting

![Inpainting](images/screenshots/inpaint.jpg)

Repaints one part of a picture and keeps the rest.

1. Choose the picture.
2. **Paint** over the part that is to change. **Erase** takes paint away. **Size** sets the brush (1–30 % of the
   shorter side of the picture). The arrow button undoes the last stroke, and the bin removes all paint.
3. Describe what should appear in the painted part, or leave the prompt empty to just remove something.
4. **Change** (default 100 %): lower values keep more of what is there.

Models that can inpaint are SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] and Fibo
2.0. *SDXL Inpainting* (in the recommended models) is trained for it and blends new parts in cleanly, about 1½ minutes
per picture on a Mac mini with 16 GB; FLUX.2 [klein] 4B takes about 2 minutes and paints the most detail; *FLUX.1 Fill [dev]* (also recommended, needs a Hugging Face token) blends in best, about 13–14 minutes. With FLUX.1 [dev] or [schnell] the page notes that a faint outline of the painted part can stay. With an empty
prompt the painted part is removed: LaMa fills it from its surroundings first and the model only refines that
(**Change** at most 40 %), so nothing new is invented there. Fibo 2.0 repaints the painted part as the prompt says (*a small red cabin*)
and ignores **Change**; outside the mask the picture stays pixel for pixel.
