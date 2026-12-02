# Getting started

### Installing

VulKara comes as a DMG. Open it and drag VulKara into *Applications*. The app and the DMG are signed with a Developer
ID and notarized by Apple, so macOS only asks once whether to open an app downloaded from the internet. A build that
was signed but not notarized is stopped by Gatekeeper at the first start on another Mac: open **System Settings →
Privacy & Security**, scroll to the message about VulKara and click **Open Anyway** (or Control-click the app in the
Finder and choose **Open**). This is needed only once.

With [Homebrew](https://brew.sh) VulKara can also be installed from the terminal: `brew install --cask revil-O/tap/vulkara`. Later versions then come
with `brew upgrade --cask vulkara`.

### The splash

At start a window with the forge picture appears: the rune hammer strikes the anvil, the sparks turn into glowing
pixels, and the valkyrie is forged from them. The name joins the two: Vulcan, the Roman god of the forge, and Kára, a
valkyrie of Norse legend. Below the name are the tagline, the version and the copyright; the picture is marked
with the EU icon *AI GENERATED* in its lower right corner. The app loads behind the
picture meanwhile (*Getting ready …*); once it is ready and the splash has been shown for five seconds, the
splash closes by itself and the app opens. A click (or ↩ or Space) closes it earlier, as soon as the app is
ready. The splash is a small window of its own: even with *Prefer tabs: Always* in the macOS settings it does not open
as a tab of the main window.

### The Start page

![Start page](images/screenshots/start.jpg)

The Start page shows three steps. Each step gets a check mark once it is done:

1. **Install a runtime** (Settings → Runtimes). A runtime is the software that runs the models. Start with
   **Diffusers (Apple GPU)**: it runs most models, and it also runs the importer, the pose detection and the content
   filter. **MLX** is faster for FLUX and Z-Image models and the only runtime for Krea 2, Ideogram 4 and FLUX 3 Image Klein. **ComfyUI** is optional
   and needed for video, upscaling and Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image and Fibo 2.0 models.
2. **Get a model** (Models → Recommended). For a first try, use *SDXL 1.0* or *DreamShaper XL v2 Turbo* on a Mac with
   16 GB of memory, or *Stable Diffusion 1.5* on one with 8 GB.
3. **Create your first picture** (Text). Describe the picture and press **Generate** or ⌘↩. The step is ticked when
   the first picture is finished (or when the history already holds one), and it stays ticked even after the history
   is emptied.

Below the steps, the page counts the installed runtimes, models and LoRAs.

The menu at the top right sets the language of the app (*System*, English, Deutsch, Español, Português (Brasil),
Português (Portugal)), the same
choice as **Settings → Appearance → Language**.

**System requirements:** macOS 14 (Sonoma) or newer on Apple silicon (M1 or newer), at least 8 GB of memory (16 GB or more for SDXL,
32 GB or more for the large FLUX models), and free space on the SSD for the runtimes (about 1–1.5 GB each) and for
the models (2–35 GB each).

**Intel Macs** get a build of their own (`VulKara-<version>-x64.dmg`, also macOS 14 or newer). It runs SD 1.x, SD 2.x
and SDXL on the processor, without a GPU (SD 1.5 at 512 px: about 15–17 s per step on a 2017 MacBook Pro with 8 GB);
MLX, ComfyUI, training and newer models such as FLUX, Chroma or Z-Image are not available there. Its PyTorch 2.2.2 is
the last one for Intel Macs and has known vulnerabilities that can not be fixed: the Intel build therefore reads no
PyTorch pickle files (`.ckpt`, `.pt`, `.pth`, `.bin`), only `.safetensors` and `.gguf`, runs no code that comes with a
model and refuses a model folder that holds Python files. Use models from sources you trust.
