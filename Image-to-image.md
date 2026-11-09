# Image to image

![Image to image](images/screenshots/image.jpg)

Turns an existing picture into a new one: another season, another style, a sketch turned into a painting.

- **Choose a picture**: click the field, or drop a picture file onto it (PNG, JPEG, WebP or BMP). The click opens
  the picture picker: your results from the history, newest first, with a search (prompt, model, page) and a
  *Favourites* filter; one click takes a picture. **From disk …** opens the file dialog instead.
- **Zoom into the picture** (here and on Inpaint, Enhance, Upscale and Restore, also while painting a mask or
  selecting objects): ⌘-scroll or pinch zooms towards the pointer, up to 800 %; scrolling then moves the picture,
  and so do Space-drag or the middle mouse button. The small controls in the lower right corner (they show when the
  pointer is over the picture) zoom out, zoom in and fit it again. Painting and clicking keep working while zoomed.
- **Change** (0.05–1): how far the result moves away from the picture. At 0.3 the colours and details change; at 0.6
  the motif changes while the composition stays; above 0.8 little of the picture remains. FLUX.2 and Qwen-Image 2.1
  models do not use this slider; they take the picture as a reference. Fibo 2.0 neither: it changes the picture as the
  prompt says (*make it a snowy night*), everything else stays. Under **More pictures** it takes up to three further
  pictures: in the prompt the picture above is <image_1>, these are <image_2> to <image_4> (*dress the person in
  <image_1> in the dress from <image_2>*). Each further picture makes the steps longer and takes more memory: with
  four pictures a step takes 3.5 to 4 times as long as with one (20 to 23 minutes per edit at 1024 px on an M2), on
  ComfyUI with about 5 GB more memory, on MLX with about 2 GB more.
- **Keep the picture (FLUX.2 [klein] 4B)**: changes only what the prompt asks for and keeps the rest: the same coast
  in a snowy night, a red coat with nothing else changed. Without it klein paints the picture anew (another coast,
  another background). A strong change of style comes out lighter (a watercolour from a photo stays close to the
  photo). It uses lrzjason's consistency LoRA at half strength (Apache-2.0, 0.4 GB, downloaded once on first use);
  off at first. About 0.3 GB more memory; 9B edits without it.
- **Prompt from picture**: writes a prompt for the chosen picture: subject, setting, light, colours, style and camera
  in one English paragraph, to change before you create. Qwen3-VL 2B (Qwen, Apache-2.0) does it on this Mac, in about
  15 s on a Mac mini M4; it is downloaded once (4.1 GB), the loaded picture model is freed for it, and the button
  waits while a job runs. A prompt already in the field is replaced only after a question. The colours of a
  black-and-white photo are its guess (it called a grey hedge dark green). Not in the remote web UI.
- The result has the proportions of the picture. For a different size, tick **Own size instead of the picture's
  proportions**.
- All other settings work as in [Text to image](Text-to-image#3-text-to-image).

<table>
<tr>
<td><img src="images/lighthouse.jpg" alt="before"><br><sub>Text to image</sub></td>
<td><img src="images/lighthouse_snow.jpg" alt="after"><br><sub>Image to image, change 0.6: <i>the same lighthouse in a snow storm</i></sub></td>
</tr>
</table>
