# Upscale

![Upscale](images/screenshots/upscale.jpg)

Enlarges a picture 2× or 4× and adds detail, using Real-ESRGAN x4plus (64 MB, BSD-3, downloaded on first use)
through the ComfyUI runtime.

- **Enlarge**: preset tiles ×1.5, ×2, ×2.2, ×2.5, ×3, ×3.5 and ×4, and a slider in steps of 0.1 for anything between.
  The model always works at 4×; a smaller factor scales its result down afterwards (cleaner than enlarging normally).
- A picture over 2048 px on the longer side is made smaller to 2048 first; the result is still the factor chosen
  times your picture, up to four times the smaller one (the result's note says so).
- The large view of any picture has an **Upscale** button that sends the picture here.

### Enhance: photo tools

![Enhance](images/screenshots/enhance.jpg)

**Enhance** (under Edit) works on a photo with small models on this Mac: no prompt, no diffusion model, and every
result goes through the queue, the content filter and the history like any other. The list on the right shows each
tool with a few words and where it runs: **GPU** (the original PyTorch weights through spandrel) or **CPU** (an ONNX
model), on a violet or teal tag. Its (i) badge has the rest: the model, what it does in full, size limits and
download size, and below a line the licence, its note and the source.

| Tool | What it does | Runs on | Size · licence |
| --- | --- | --- | --- |
| **Upright** | straightens converging verticals of buildings photographed from below or above, without a model; the empty corners are cut off. **Strength** sets how far (70–90 % often looks more natural). A photo without clear verticals, or one taken almost straight up, stays as it is | CPU | built in · VulKara |
| **Horizon** | turns a tilted photo straight (horizon, shore, buildings), without a model. **Automatic** measures the tilt from the long lines of the photo; switched off, you set the **Angle** by hand (±15°, steps of 0.1°). A photo without a clear horizon or clear verticals stays as it is, and the result says so | CPU | built in · VulKara A hazy horizon (grey sky over grey sea) is often not found: then set the angle by hand. |
| **Lens distortion** | removes barrel distortion (wide-angle lenses, action cameras) and pincushion distortion, also from JPEG, HEIC and PNG, no RAW needed. **Automatic** measures it from the long straight lines of the photo; switched off, the **Strength** slider (−100 to +100; 0 = nothing, plus = barrel, minus = pincushion) sets it by hand. A photo without long straight lines stays as it is; fisheye photos are not meant for it | CPU | built in · VulKara |
| **Sharpen (NAFNet)** | removes blur from shaken or slightly out-of-focus photos | CPU | 92 MB · MIT |
| **Denoise (SCUNet)** | removes the noise of real photos (high ISO, low light) | GPU | 72 MB · Apache-2.0 |
| **Upscale ×4 (SwinIR)** | enlarges real photos four times and recreates fine detail; a picture over 2048 px on the longer side is made smaller to 2048 first (the result's note says so), so results reach at most 8192 px | GPU | 67 MB · Apache-2.0 |
| **JPEG cleanup (FBCNN)** | removes the blocks and halos of strong JPEG compression; finds the quality itself | GPU | 288 MB · Apache-2.0 |
| **Remove background (BiRefNet)** | the main subject on a transparent background, or its mask | CPU | 115 MB · MIT |
| **Select objects (SAM 2.1)** | click on what to select (⌥-click on what does not belong to it) | CPU | 155 MB · Apache-2.0 |

- **Edges** (Upright, Horizon and Lens distortion): turning or bending a photo leaves empty corners. **Crop** (the
  default) cuts them away, the photo gets a little smaller. **Fill** lets LaMa, the model of Restore, paint them from
  the picture; it works up to about 12 % empty area, with more the photo is cropped and the result says so (the same
  if the model cannot be loaded). LaMa is downloaded once (0.2 GB) when first used. **Transparent** leaves the corners
  empty (a PNG with transparent corners); the button **Fill edges with an image model** under the result then opens
  [Inpainting](Inpainting#6-inpainting) with the picture and the empty corners as the mask. Transparent is offered for one
  picture, not for a batch. Fill works well on sky and similar areas; for buildings at the edge of the picture the
  filled area can look milky, there Crop or an image model is the better choice.
- **Automatic** (Horizon, Lens distortion) works picture by picture, also in a batch; an angle or strength set by hand
  applies to all pictures. What was measured is in the result's note (for example *Horizon levelled by 2.3°*).

![Enhance: Horizon, Lens distortion and Edges](images/screenshots/enhance_geometry.jpg)

- **Download** fetches a tool once from its publisher at a fixed, checked version (a Hugging Face commit or a GitHub
  release file with its checksum); all six are free to use, also commercially. The trash icon moves an installed
  tool to the Trash. The GPU tools need the Diffusers runtime with spandrel: an older runtime offers the update in
  Settings → Runtimes.
- **Strength** mixes the result of Sharpen, Denoise or Upscale with the original (100 % = only the tool's result).
- **JPEG quality** (JPEG cleanup): *Auto* lets the tool estimate how strongly the picture was compressed. Tiles 10–90
  and a slider set it by hand: a lower quality cleans more strongly (blocks, halos, but also fine detail), a higher
  one more gently.
- **Character** (Denoise): *Natural* keeps the photo faithful; *Sharp* uses SCUNet's GAN weights, crisper, with fine
  texture made up where the noise was. Sharp is downloaded once (72 MB) when first used.
- **Character** (Upscale ×4): *Standard* is SwinIR; *Natural (slow)* uses 4xBHI_dat2_real by Philip Hofmann
  (CC BY 4.0), which keeps the most natural texture (asphalt, brick, foliage) but takes about three times as long; on
  very noisy pictures it can turn the noise into a fine grid, there Standard is better. It is downloaded once (140 MB)
  when first used. On a 16 GB Mac mini a 512 px photo became 2048 px in about 24 s, the first download included (MEASUREMENTS 7ce).

  ![Upscale ×4 with Natural (slow)](images/screenshots/enhance_natural.jpg)

- *Detailed (AI, very slow)* uses SeedVR2-3B by ByteDance Seed (Apache-2.0), a diffusion model run by the MLX
  runtime: it rebuilds faces, foliage and fine structure clearly better than the other two, but it **invents detail**:
  lettering, number plates and small structures can come out other than in the photo (the **!** beside Character
  says so). Not for documents, text or evidence. It is downloaded once (7.3 GB) when first used; the picture model
  loaded before is freed while it runs. On a 16 GB Mac mini a 512 px photo became 1024 px in about 40 s and 2048 px in
  about 2 minutes, at most 11.3 GB of memory; the result is at most 2048 px on the longer side (MEASUREMENTS 7cl).

  ![Upscale ×4 with Detailed (AI, very slow)](images/screenshots/enhance_detailed.jpg)

- **Character** (Remove background): *Standard* is BiRefNet; *Apple Vision (fast)* uses the subject finder built into
  macOS, the same as *Select subject* in the mask brush: about 0.2 s instead of 5 s and hardly any memory instead of
  about 9 GB, nothing to download. With one clear subject both cut equally well (Apple Vision's edge is a little
  softer); with several things it keeps everything in the foreground (a whole group, the plate beside the glass) where
  BiRefNet takes the most striking one, and in a picture without a clear subject it finds nothing and says so: then
  take Standard (MEASUREMENTS 7cm).

  ![Remove background with Apple Vision (fast)](images/screenshots/enhance_vision.jpg)

**Several pictures at once.** *Several pictures …* in the empty picture field (or more than one picture dropped onto
it) makes a batch: the chosen pictures, or every picture of a chosen folder (not its subfolders), up to 100, appear as
a list. The settings on the right count for each; *Apply to all* puts one job per picture into the queue, and they run
one after another. *Cancel the rest* takes out those still waiting. A picture the tool can not take (Apple Vision finds
no subject) fails on its own with its message, the others go on. *Select objects* needs clicks on each picture and so
does not work in a batch. On a 16 GB Mac mini Denoise took 66 s for 12 pictures of 1024 px.

![A batch of pictures on Enhance](images/screenshots/enhance_batch.jpg)
- **Enlarge** (tools that enlarge, such as Upscale ×4): the same preset tiles and slider as on the Upscale page; the
  result is that many times the size of your picture.
- **Remove background**: *Transparent* gives a PNG with a transparent background, *Mask* the mask in black and white.
- **Select objects**: every click refines the selection, which shows over the picture (everything else dimmed).
  **Cut out** and **Save mask** make a picture of it; **Paint in Inpaint** opens the Inpaint page with the picture
  and the selection already painted as the mask, ready to be painted anew.
- **Import a model file**: other photo models, if their licence allows it. PyTorch weights (.pth, .safetensors) run
  on the GPU when spandrel knows the architecture (ESRGAN, SwinIR, HAT, DAT, NAFNet, SCUNet, FBCNN, SPAN, OmniSR and
  others; colour picture in and out, enlarging 1, 2, 3, 4 or 8 times); .pth files are read without running any code
  they might carry. ONNX models run on the CPU and are checked first: one picture in (1 × 3 × height × width), one
  picture out (the same size or 2, 3, 4 or 8 times larger) or a mask, values 0–1 or 0–255; models with operators of
  their own are refused. Large pictures are worked on in tiles.
- Rough times on an M2 for a 768 × 768 photo: JPEG cleanup 2 s, Denoise 4 s, Remove background 8 s,
  Sharpen 15 s, Upscale ×4 35 s; a click when selecting a few hundredths of a second.
