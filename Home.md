# VulKara

[English](Home) · [Deutsch](Home-de) · [Español](Home-es) · [Português (Brasil)](Home-pt-BR) · [Português (Portugal)](Home-pt-PT)

![VulKara](images/banner.jpg)

**VulKara** is *your local AI image generator with high privacy*: a Mac app that makes pictures and short videos,
repaints and extends them, and restores old photos — all computed on the Mac itself. Prompts, pictures and paths
never leave the Mac; the network is only used to download the runtimes, the models and the descriptions of LoRAs, and to look for updates.

VulKara is free. It runs on every Mac with Apple silicon (M1 or newer) and is tuned for small Macs too: a Mac mini
with 16 GB runs SDXL, FLUX.2 [klein], Z-Image and, streamed from the SSD, even the large FLUX.1 and Qwen-Image models.

[Download the latest release](https://github.com/revil-O/VulKara/releases) · [Source code](https://github.com/revil-O/VulKara) ·
[Changelog](https://github.com/revil-O/VulKara/blob/main/CHANGELOG.md) · [Buy Me a Coffee](https://buymeacoffee.com/revil.0) · [Discord](https://discord.gg/SDnSHZfQY)

## What it does

| | |
| --- | --- |
| <img src="images/icons/type.svg" width="18" alt=""> **[Text to image](Text-to-image)** | Pictures from a description, on SD 1.5, SDXL, SD 3.5, FLUX.1, FLUX.2 [klein], Chroma, Z-Image, Qwen-Image, Krea 2, Ideogram 4 and Anima models, with styles, LoRAs and control pictures (pose, depth, edges). |
| <img src="images/icons/images.svg" width="18" alt=""> **[Image to image](Image-to-image)** and <img src="images/icons/eraser.svg" width="18" alt=""> **[Inpainting](Inpainting)** | A new picture from a picture and a description; a painted part repainted. |
| <img src="images/icons/frame.svg" width="18" alt=""> **[AI Canvas](AI-Canvas)** | An endless surface: pictures as layers, a frame the model paints in, extending pictures over their edges. |
| <img src="images/icons/clapperboard.svg" width="18" alt=""> **[Video](Video)** | Short videos: with sound from a prompt or a start picture (LTX-2.3), from a start picture (Wan 2.2). |
| <img src="images/icons/maximize-2.svg" width="18" alt=""> **[Upscale and Enhance](Upscale)** | Enlarging with detail, and photo tools on the GPU: denoise, sharpen, JPEG cleanup, cut out, select objects. |
| <img src="images/icons/wand-sparkles.svg" width="18" alt=""> **[Restore](Restore)** | Old photos: colour cast, dust and scratches, damage repaired by AI under guard rails, soft detail rebuilt, faces restored, black and white coloured. |
| <img src="images/icons/person-standing.svg" width="18" alt=""> **[Pose editor](Pose-editor)** and <img src="images/icons/sparkles.svg" width="18" alt=""> **[Illusion](Illusion)** | Poses as skeletons for control pictures; patterns and words hidden in pictures. |
| <img src="images/icons/layers.svg" width="18" alt=""> **[LoRAs](LoRAs)** and **[Training](Training)** | LoRAs explained and compared, baked into models of their own, trained from your own pictures. |
| <img src="images/icons/boxes.svg" width="18" alt=""> **[Models](Models)** | Recommended models with their memory needs and licences, imports from Hugging Face, Civitai or disk, helper models. |
| <img src="images/icons/shield-check.svg" width="18" alt=""> **[Privacy and safety](Privacy-and-safety)** | Offline by design, a content filter on every result, the EU icon for AI content, pages that only see the pictures they were given. |

## Start here

1. [Installation](Installation): the DMG, the first start, runtimes and a first model.
2. [Quick start](Quick-start): the first picture in five steps.
3. [The window](The-window): navigation, the queue and the status bar.
4. [Memory and hardware](Memory-and-hardware): which models fit which Mac, SSD streaming, the Hardware page.

## For developers

[Architecture](Architecture) · [How the pipelines work](Pipelines) · [Developer guide](Developer-guide) ·
[Concept: Characters](Concept-Characters)

## Screens

| | |
| --- | --- |
| ![Text to image](images/screenshots/text.jpg) | ![Restore](images/screenshots/restore.jpg) |
| ![Models](images/screenshots/models_recommended.jpg) | ![Hardware](images/screenshots/hardware.jpg) |

The pictures in this wiki were made with VulKara and carry the EU icon *AI GENERATED*.
