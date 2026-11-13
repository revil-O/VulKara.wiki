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
| **Sharpen (NAFNet)** | removes blur from shaken or slightly out-of-focus photos | CPU | 92 MB · MIT |
| **Denoise (SCUNet)** | removes the noise of real photos (high ISO, low light) | GPU | 72 MB · Apache-2.0 |
| **Upscale ×4 (SwinIR)** | enlarges real photos four times and recreates fine detail; a picture over 2048 px on the longer side is made smaller to 2048 first (the result's note says so), so results reach at most 8192 px | GPU | 67 MB · Apache-2.0 |
| **JPEG cleanup (FBCNN)** | removes the blocks and halos of strong JPEG compression; finds the quality itself | GPU | 288 MB · Apache-2.0 |
| **Remove background (BiRefNet)** | the main subject on a transparent background, or its mask | CPU | 115 MB · MIT |
| **Select objects (SAM 2.1)** | click on what to select (⌥-click on what does not belong to it) | CPU | 155 MB · Apache-2.0 |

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
