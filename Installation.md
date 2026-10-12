# Installation

## What you need

| | Minimum | Better |
| --- | --- | --- |
| Mac | Apple silicon (M1 or newer), macOS 14 or newer | M2 Pro, M3, M4 or newer |
| Memory | 8 GB (SD 1.5) | 16 GB for SDXL, FLUX.2 [klein], Z-Image; 24 GB or more for the large FLUX.1 and Qwen-Image models without streaming |
| Disk | about 1–1.5 GB per runtime, 2–35 GB per model | an external SSD for the models (exFAT and APFS both work) |

VulKara is not available for Intel Macs or other systems: it runs the models on the Apple GPU (Metal).

Nothing has to be installed first: no Homebrew, no Python, no Xcode command line tools. VulKara downloads its own
Python (with uv, at a checked version) and only ready-built packages into its runtimes folder; the Python of the
Mac is never used or changed.

## Download and open

1. Download `VulKara-<version>-arm64.dmg` from the [releases](https://github.com/revil-O/VulKara/releases).
2. Open the DMG and drag **VulKara** into *Applications*.
3. Start VulKara from *Applications*.

The app is signed with a Developer ID and notarized by Apple (from 0.4.15 on), so macOS only asks once whether to
open an app downloaded from the internet. Releases before 0.4.15 were not notarized: macOS stops them at the first
start; open **System Settings → Privacy & Security**, scroll to the message about VulKara and click **Open Anyway**
(needed only once).

## The first start

The splash shows the forge picture while the app loads. Then the **Start** page lists three steps:

![Start page](images/screenshots/start.jpg)

1. **Install a runtime** (Settings → Runtimes). A runtime is the Python software that runs the models; VulKara
   downloads it into its own folder with `uv`, nothing is installed system-wide.
   - **Diffusers (Apple GPU)**: start with this one. It runs most models and also the importer, the pose and depth
     detection, the photo tools, Restore and the content filter. About 0.9 GB.
   - **MLX**: faster for FLUX and Z-Image models, the only runtime for Krea 2 and Ideogram 4. About 1 GB.
   - **ComfyUI**: optional, for video (Wan 2.2), upscaling and Anima models. About 1.5 GB. It runs as a background
     process locked with a key only VulKara knows.
2. **Get a model** (Models → Recommended). Each recommendation shows its memory needs and licence. For a first try:
   *Stable Diffusion 1.5* on 8 GB, *DreamShaper XL v2 Turbo* or *FLUX.2 [klein] 4B* on 16 GB.
3. **Create your first picture**: see [Quick start](Quick-start).

## Where things go

| What | Default place | Changed in |
| --- | --- | --- |
| Models | `~/VulKara/models` | Settings → Folders |
| LoRAs | `~/VulKara/loras` | Settings → Folders |
| Pictures and videos | `~/VulKara/images` | Settings → Folders |
| Helper models (ControlNets, detectors, content filter, photo tools) | `~/VulKara` | Settings → Folders |
| Runtimes, settings, history, logs | `~/Library/Application Support/VulKara` | runtimes: Settings → Folders |

Models and LoRAs can live on an external drive; when it is not connected, the models on it are shown as missing and
come back when it is. Details: [Where the data is](Where-the-data-is).

## Updating

A new release is installed the same way, over the old app; settings, history, runtimes and models stay. Runtime
updates are offered in Settings → Runtimes (VulKara looks for them once a day if you allow it, see
[Settings](Settings)).

## Removing

Drag VulKara to the Trash. Its data stays in the folders above until you move them to the Trash too.
