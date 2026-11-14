# AI Canvas

![AI Canvas](images/screenshots/canvas.jpg)

An endless surface on which pictures are painted, extended and repainted. The orange **frame** marks where the next
picture appears. What **Generate** does depends on what is inside the frame:

| In the frame | Result |
| --- | --- |
| nothing | a new picture |
| partly a picture | the empty part is filled so that it continues the picture (outpainting) |
| a picture with mask strokes | the masked part is repainted |
| a picture without mask strokes | a variation (with **Change** 0.1–0.9) |

The panel always explains which of these will happen.

**Tools and keys:**

| | |
| --- | --- |
| **Move** (V) | Drag a picture to move it. Drag a corner of the selected picture to resize it: the opposite corner stays and the proportions are kept (hold ⇧ for free proportions); its size shows below it. Drag the frame's border, or an empty part of it, to move the frame (it snaps to 8 px). Drag empty space to move the view. |
| **Fit into the frame** | Makes the selected picture as large as fits into the frame, centred, proportions kept. |
| **Frame corners** | The round handles at the frame's corners resize it freely: the opposite corner stays, the sides snap to 64 px, from 256 to 2048 px and at most twice the model's pixels (SDXL: about 2 megapixels), so a 16 GB Mac keeps up. The frame then reads *free*; a ratio button sizes it anew. |
| **Mask brush** (B) | Paint the part to repaint inside the frame. The brush size is 8–200. |
| Scroll / pinch, ⌘-scroll | Scrolling moves the view; pinching or ⌘-scrolling zooms (5 %–400 %). |
| ⌫ | Removes the selected picture. |
| ⌘Z | Undo (up to 50 steps). |
| **Show everything** | Fits the view to all pictures. |

- **Add a picture** places a picture at the frame, chosen in the picture picker (from the history or from disk).
- Below the surface, a row shows this page's queue and recent results, like the other pages: a waiting or running
  job with its progress, a finished picture to open in the large view. A finished picture also appears on the surface
  where the frame was.
- **Export PNG** saves all pictures as one PNG file.
- **Frame** sets the proportions: 1:1, 3:4, 4:3, 16:9 or 9:16, or drag the frame's corners for any size.
- Extending needs an SDXL, SD 3.5, FLUX.1, Chroma or Z-Image model, or an inpainting model. Other models are marked *(new pictures
  only)*.
- **Extending with FLUX.2 [klein] 4B** takes fal's outpaint LoRA (73 MB, downloaded the first time): the new part goes
  on with the picture's lines, light and people, also a person cut by the edge. The picture itself stays to the pixel,
  only the new part is painted; a prompt is optional and is added to the LoRA's own. About 105–125 s and 10 GB on a
  16 GB Mac mini. Very wide borders (a quarter of the picture on every side) can drift in colour. With
  FLUX.2 [klein] 9B chosen, extending runs on an installed klein 4B with the LoRA, unless LoRAs of its own are chosen
  (9B left the edge smeared in 7 of 10 test pictures); the job's note says so. With LoRAs of its own or
  without a klein 4B, 9B extends itself, without the smeared edge.

  ![Extending with FLUX.2 [klein] 4B](images/screenshots/canvas_extend.jpg)
- The canvas, including its pictures, view, prompt and model, is kept after a restart.
