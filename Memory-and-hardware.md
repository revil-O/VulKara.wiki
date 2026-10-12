# Memory and hardware

Apple silicon shares one memory between CPU and GPU (unified memory). Metal lets one process use about three quarters
of it (74 %): about 11.8 GB on a 16 GB Mac, 17.8 GB on 24 GB. That is the room a model has on the GPU, beside macOS
and the other apps.

## Which models fit which Mac

| Mac | Runs well | Runs with compression or streaming |
| --- | --- | --- |
| 8 GB | SD 1.5 and its fine-tunes | SDXL slowly |
| 16 GB | SDXL, DreamShaper XL Turbo, FLUX.2 [klein] 4B, Z-Image Turbo, SD 3.5 Medium | FLUX.1 [schnell] and [dev], Chroma, Qwen-Image 2.1, FLUX.2 [klein] 9B, Krea 2 |
| 24 GB | all of the above; FLUX.1 in 8 bit | FLUX.1 [dev] in 16 bit, Qwen-Image in 16 bit |
| 32 GB and more | everything, most models in 16 bit | — |

Models → Recommended shows each model's needs for *this* Mac (RAM, download size, whether it is streamed) before you
install it.

## The memory plan

Before a model is loaded, the engine plans where every part goes:

1. **16 bit** when it fits.
2. **Compressed** (8 bit, for some text encoders 4 bit) when it does not; the compressed weights are cached on the
   disk so the next start is fast.
3. **Streamed from the SSD** when even that does not fit: only the block of the model that is computing stays in
   memory, the others wait on the SSD. The picture keeps its full 16-bit quality; it is slower. GGUF files (and FP8
   files, stored as 8-bit GGUF on import) stream too: the first time, the file is unpacked into the streaming cache
   (a few minutes, as much disk space as the 16-bit model); later only the cache is read.

On a 16 GB Mac at 1024 px the reading hides behind the computing (1–6 % waiting): streaming costs little time there.
A streaming cache on the internal SSD reads about three times faster (2.7–3.3 GB/s) than one on a USB SSD (0.9 GB/s).
Settings → Engine sets *Load large models piece by piece from the SSD* (When needed / Always / Never) and the folder of
the streaming caches.

**A model copied from another Mac** does not run: what its import decided (the memory plan, FP8 stored as GGUF,
the compressed copies) belongs to the Mac it was imported on. The Models page marks it *Imported on another Mac* and
offers **Import again** (from its original file, Hugging Face or Civitai) or **Remove**. Import models on the Mac
that runs them, rather than copying the models folder.

**Memory kept free for other apps** (Settings → Engine) reserves memory for the rest of the Mac; 0 is automatic
(20 %, at least 4 GB).

## The Hardware page

![Hardware](images/screenshots/hardware.jpg)

- **CPU and memory**: the chip, its performance and efficiency cores, the unified memory and the Metal budget.
- **GPU**: the GPU cores and which engines use it.
- **Resource monitor**, every two seconds: the memory VulKara and its engines hold, what the system uses, the **CPU**
  and the **GPU** load as level meters, the streaming caches and the free room on their disk.
- **Guard rails**: the memory kept free, which models are streamed, step caching and the preferred runtime.
- **Copy info** puts a short summary on the clipboard, for a bug report.

The status bar at the bottom shows the same at a glance: memory, CPU, GPU and the streaming caches; a click opens
the Hardware page.

![Status bar](images/screenshots/status_chips.png)

## Speed-ups

- **Step caching** (Settings → Engine): steps whose result barely changes reuse the step before. *Light* is
  practically identical to off and about 1.2× faster on FLUX.1 [dev]; *strong* is about 2× faster and loses fine
  detail. It works on FLUX.1 with the Diffusers runtime; FLUX.2, Qwen-Image, Z-Image, SD 1.x, SDXL and Chroma run
  without it.
- **Turbo models and LoRAs** need 4–8 steps instead of 20–50.
- **MLX** (Settings → Runtimes) is often faster than Diffusers for FLUX and Z-Image.

All measurements, with machine and date: [MEASUREMENTS.md](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md).
