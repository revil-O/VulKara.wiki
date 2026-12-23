# Models

**Recommended** starts with the Mac it runs on (for example *MacBook Pro (13-inch, M2, 2022) · 24 GB*); a model that
fits only streamed from the SSD shows *SSD streaming* with a **!**.

The Models page has five tabs: **Installed**, **Recommended**, **Add**, **Radar** and **Updates**. Downloads and imports run one after the
other and are shown at the top of the page with their progress. Models and LoRAs are only installed while the models
disk has at least 50 GB free; with less, the import is refused and says how much is free (the finders mark such cards
and do not install them). A download that gets no data for 3 minutes is stopped and tried once more; if it stalls
again, the import ends with a note to check the internet connection (files already complete are kept). A slow
download goes on as long as data keeps coming.

### Installed

![Installed models](images/screenshots/models.jpg)

#### Helper models

![Helper models](images/screenshots/models_helpers.jpg)

**Helpers** (or *All*, below the models and LoRAs) shows the small models the app's tools use, in a tint of their own,
each with a picture of what it does: the **content filter** (nudity and age estimate), **Restore** (LaMa fills
damage, DDColor colours), **pose and depth detection** (DWPose, Depth Anything), the **ControlNets** of every model
family, **Real-ESRGAN** for Upscale and the **photo tools** of Enhance. The count says how many of them are on this Mac.

- Each is downloaded when it is first needed anyway; **Download** fetches it ahead (useful before going offline).
- **Move to Trash** frees its space; it comes back the next time it is needed. The content filter is *Required*: it
  checks every result and can not be removed.
- Every helper is fetched at a fixed, checked version (commit and SHA-256), never a newer one unseen; one that was
  downloaded before is checked once.

**Installed** lists everything on this Mac, grouped by kind: **Image models**, **Video models** and **LoRAs**, each
group with its own tint and its count. *All / Models / LoRAs* and the search narrow the list. A model card shows its
architecture and the memory it needs, *needs about … GB RAM (calculated)*: the (i) next to it explains that this is
worked out from the model with its compression, plus room for macOS and other apps, a LoRA card the family (and sub-base) it is for and its trigger words, and a
*ComfyUI* or *Video* tag where it applies. The buttons on a card:

- <img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> (models only): LoRAs for this model on Civitai or Hugging Face, see [LoRAs for a model](#loras-for-a-model).
- the arrow opens its source page on Hugging Face or Civitai;
- the pencil gives it a name of its own in the app, see [Names in the app](#names-in-the-app);
- **Show in Finder** shows its folder, and **Move to Trash** removes it (it can be put back from the Trash). A model
  that was added as a folder in place is only unlinked; its files stay where they are.

### Models copied from another Mac

An import decides for the Mac it runs on: the memory plan, whether an FP8 file is stored as 8 bit GGUF, the
compressed copies kept for later. A model folder copied from another Mac (for example imported on a Mac with 24 GB
and copied to one with 16 GB) was not imported here, so it does not run here: its card says *Imported on another
Mac* with a **!** that tells which Mac (by its memory), and a job, a bake or a training with it is refused with the
same advice. Two buttons on its card:

- **Import again** moves the copy to the Trash and imports the model again on this Mac from where it came from, under
  the same name: the file on this Mac (when it is still at the same place), the Hugging Face repository or the Civitai
  page. It is checked first; a model that can not be imported here (too large for this Mac) is left as it is.
- **Remove** moves it to the Trash.

Without its original file (a file that is not on this Mac, a baked model) there is only **Remove**: remove it and
import the model from its file under **Add**. Each import notes the Mac it was made on in `model.json`
(`imported_on`: an id made from the Mac, not its serial number or UUID, and its memory); older imports are told by
the memory their plan was made for.

**Incomplete models.** A model whose folder holds no weight files (an import that was cancelled, or files that were deleted) is marked *Incomplete – import again or remove* on its card, with a **!** that gives the reason; a job, a bake or a training with it is refused with a clear sentence instead of an engine error. **Import again** and **Remove** work as described above; without a known source there is only **Remove**. A model whose files are on a drive that is not connected is not flagged.

**Tight on memory.** Qwen-Image 2.1 (Diffusers) on a 16 GB Mac carries the tag *Tight on memory*: its memory plan includes the peak of reading a new prompt (measured about 12.3 GB, [Measurements](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md) 7do), a little more than the plan leaves free. The **!** explains it, including the one-time conversion to 8 bit at the first start, which uses the swap. On 24 GB the same tag is calculated, not measured. Models imported earlier get the tag through the one-time library check at the first start of this version.

### Model families

| Family | Runtime | Notes | Model / pictures commercially |
| --- | --- | --- | --- |
| Stable Diffusion 1.5, 2.x | Diffusers | also inpainting checkpoints | yes / yes (Open RAIL, use restrictions) |
| SDXL, incl. Turbo, Pony, Illustrious, NoobAI | Diffusers | LoRAs of Pony, Illustrious and NoobAI are told apart from plain SDXL ones; also inpainting checkpoints (9 channels); a checkpoint file becomes a Diffusers folder once (at import, an older import on its first load), which needs less swap while loading on 16 GB | yes / yes (Open RAIL++) |
| Stable Diffusion 3.5 Medium / Large | Diffusers | | with conditions (below USD 1 million revenue) |
| FLUX.1 [schnell] / [dev] | Diffusers or MLX | also GGUF files | schnell yes / yes; dev no / yes |
| Chroma (Chroma1-HD, -Base, -Flash, fine-tunes) | Diffusers | true guidance with a negative prompt (two passes per step, so slower than FLUX.1; Chroma1-Flash needs 12 steps and no guidance – about 7 minutes per picture at 1024 px on an M2 with 24 GB instead of about 52); computed in float16 on M1/M2, about 40 % faster than bfloat16; safetensors and GGUF; single files take FLUX.1's T5 and VAE | yes / yes (Apache 2.0) |
| FLUX.2 [klein] 4B / 9B, FLUX.2 [dev] | Diffusers; [klein] also MLX; [klein] 4B also as a ready-made MLX package in 4 bit (text to image) | image to image takes the picture as a reference; LoRAs kept apart by size | 4B yes / yes; 9B and [dev] no / yes |
| Qwen-Image (and its 2512 update) | Diffusers | GGUF files or the repository; true guidance | yes / yes (Apache 2.0) |
| Qwen-Image 2.1 | Diffusers (diffusers 0.41, Settings → Runtimes → Update); a self-import also MLX from 36 GB (text to image; computed, not measured) | GGUF files or the repository; generates and edits | no / no (Qwen Research License) |
| Z-Image (Z-Image-Turbo, Z-Image Base, fine-tunes) | Diffusers; the repository also MLX (text to image); Z-Image Turbo also as a ready-made MLX package in 4 bit (text to image) | Turbo: 9 steps without guidance; Base: about 30 steps with guidance 3–5 and a negative prompt (the name or Civitai's base model tells which; guidance up to 1 is off); safetensors (also FP8) and GGUF, single files get the Qwen3 text encoder and VAE from the Turbo or Base repository; image to image and inpainting with Diffusers. Tested on an M2 with 24 GB: Turbo about 5½ minutes per picture at 1024 px with MLX (8 bit), 6½ with Diffusers; Base about 33 minutes at 30 steps with guidance (MLX); LoRAs in kohya and ComfyUI names in both runtimes | yes / yes (Apache 2.0) |
| Krea 2 | MLX | | with conditions (below USD 1 million revenue, content filter required) |
| FLUX 3 Image Klein (distilled, Base) | MLX (flux3-mlx) | Black Forest Labs' repository (18.9 GB download, about 19 GB RAM) or VisualInference's MLX repositories in 6 bit (8.4 GB, runs on 16 GB Macs) and 8 bit (9.6 GB); distilled: 16 steps without guidance, Base: 50 steps with guidance 3.5; image to image takes the picture as a reference; LoRAs in Black Forest Labs', diffusers and kohya names; about 6 minutes per picture at 1024 px on an M2 with 24 GB | no / with conditions (below USD 5 million revenue, content filter and AI disclosure) |
| Ideogram 4 | MLX | refuses nudity by itself | no / no |
| Anima | ComfyUI | | no / yes |
| Lumina 2 (NetaYume, Neta Lumina) | ComfyUI | the system prompt the model expects goes before the prompt by itself (the anime fine-tunes use their own); about 30 s per step at 1024 px on an M2 with 24 GB | yes / yes (Apache 2.0) |
| ERNIE-Image (Turbo, SFT) | MLX | strong on text in pictures, posters and comics; Turbo 8 steps without guidance, about 6 minutes per picture at 1024 px (4 bit) on an M2 with 24 GB; its own prompt enhancer on request (option Prompt enhancer next to Generate, 7.7 GB downloaded once); text to image | yes / yes (Apache 2.0) |
| Fibo 2.0 Edit Turbo (also Dev) | ComfyUI; MLX (8 bit) | Bria AI's 8B model; Qwen3-VL 4B reads the prompt and the picture (8 bit, on the CPU), the transformer in 8 bit, computed in float16; edits a picture by instruction (Image to image), only inside a mask (Inpainting, AI Canvas) and paints new pictures, 4 steps without guidance (Dev: 50 steps, guidance 5, two passes per step: about an hour per new picture, two per edit): about 6 minutes per edit and 3 per new picture at 1024 px on an M2 with 24 GB; an edit needs about 14.5 GB, so not for 16 GB Macs; there the MLX version runs (mflux-community's 8 bit files: about 11 GB, the text encoder only for the prompt, about 7 minutes per edit); up to four pictures together (More pictures), LoRAs in diffusers' or ComfyUI's layout (each runtime gets its own, converted once) | no / no (CC BY-NC 4.0) |
| MOSS-Image (also the 8-step DMD version) | ComfyUI | text in pictures (English and Chinese), posters and layouts; Qwen 3.5 9B reads the prompt (4 bit, on the CPU), the transformer in 8 bit, computed in float16 (sizes up to 2048 px); the maker's settings: 50 steps, guidance 3, layer 22 skipped in the negative branch, about 48 s per step at 1024 px on an M2 with 24 GB (40 minutes per picture); the 8-step version without guidance about 4½ minutes; 8.4 GB at most on 16 GB; text to image, image to image and LoRAs; layouts as JSON (chapter 3) | yes / yes (Apache 2.0) |
| Ming-Image 0.2 Design | ComfyUI | inclusionAI's 6B model for design, posters and text in pictures; Ling-mini-2.0 reads the prompt (W4A8, 12.8 GB), the image part in 8 bit (Comfy-Org's files; an image part you import yourself, GGUF too, gets the same text encoder and VAE); the maker's settings: 12 steps, guidance 1, Euler; 1024 px on 16 and 24 GB, 2048 px from 32 GB; about 21.5 s per step at 1024 px on a Mac mini M4 with 16 GB (about 7 minutes per picture), where the text encoder may use the swap; text to image and image to image, no LoRAs | yes / yes (MIT) |
| AuraFlow, Pony V7 | ComfyUI; the repository Diffusers | on ComfyUI the transformer as GGUF (Pony's Q8_0 / Q4_0); prompts padded to 768 tokens as in Pony's workflow; about 50 s per step at 1024 px on an M2 with 24 GB; the repositories (fal/AuraFlow-v0.3, purplesmartai/pony-v7-base) on Diffusers, there 8 bit on 16 GB; LoRAs for ComfyUI work on both | with conditions (Pony License) |
| Wan 2.2 5B / 14B (video) | ComfyUI | from a start picture | yes / yes (Apache 2.0) |
| LTX-2.3 (video with sound) | MLX (ltx-2-mlx) | dgrauet's 4 bit MLX files (20.5 GB) and Gemma 3 12B as a helper model (8.1 GB); from the prompt or a start picture, 1–5 s at 24 fps, distilled to 8 + 3 steps; about 5 minutes for 2 s and 10 for 5 s at 896 × 512 on a Mac mini M4 with 16 GB, 9.6 GB at most | with conditions (below USD 10 million revenue) |
| LTX-2.5 (video with sound) | MLX (ltx-2-mlx) | dgrauet's 4 bit MLX package (30.2 GB, gated: accept the licence on Hugging Face, access token), the text encoder Gemma 4 inside; from the prompt or a start picture, 1–20 s or Automatic, 24 or 30 fps, up to 720p, distilled to 8 + 3 steps; about 5 minutes for 2 s, 8–10 for 5 s and 35–52 for 20 s (768 × 512 to 704 × 704) on a Mac mini M4 with 16 GB, 9.7 GB at most | with conditions (LTX-2.x Community License, below USD 10 million revenue) |

The Licenses page has the full terms. *Preferred runtime* in Settings decides between Diffusers and MLX where both can
run a model.

### Names in the app

The pencil on a card (and in the LoRA panel) gives a model or LoRA a name of its own, for example
*Juggernaut XL – photos* for `JuggernautXL_v7_f8_SDXL`. Only the app uses this name, in the model lists, the job bar,
the history and the large view. The folder and its files keep their names, so jobs, the history and *Use these
settings* still find the model. The card shows the folder's name below the new one, and the search finds both
names. Leave the field empty and save to bring back the folder's name. The name is kept as `display_name` in the
model's `model.json` (`lora.json` for LoRAs), so it is not lost when the app is installed again.

### LoRAs for a model

![LoRAs for a model](images/screenshots/lora_finder.jpg)

<img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> on a model's card lists LoRAs made for that model on Civitai or Hugging Face, the most downloaded first.
**Find LoRAs** above the cards does the same without picking a model first. The list follows the model's base: a
Pony or Illustrious checkpoint gets Pony or Illustrious LoRAs (taken from what Civitai says about the checkpoint, or
from its name), a FLUX.1 [dev] model gets FLUX.1 [dev] LoRAs, a FLUX.2 [klein] 9B model gets [klein] 9B LoRAs. The menu
next to the source switch picks another base, and the search field (Return) narrows the list.

Each card shows a preview, the makers, the base, downloads, likes, trigger words, the size and a line on the licence.
**Install** puts the LoRA into the downloads at the top of the page; it then appears under LoRAs and on the LoRA page.
For a Hugging Face repository with several files, the menu on the card picks the file. For a Civitai LoRA or model with several versions, the **Version** menu picks one (name, base, date; *for another base*, *installed*); picture, trigger words and size follow it. A second version of one that is installed goes beside it, with the version in its name. Some LoRAs need an access token
or a licence accepted on their page; the card says so. The arrow opens the LoRA's page in the browser.

While nudity is not allowed (Settings → Content), LoRAs and pictures for adults are left out: those Civitai marks as
adult or tags or names so, and Hugging Face repositories tagged *not-for-all-audiences*. With nudity allowed, previews
marked as adult are blurred until clicked. The lists are read from the public pages of both sites without a token and
kept for ten minutes; a search sends nothing but the base and the search words.

### Finding models

![Finding models](images/screenshots/model_finder.jpg)

**Find models** above the cards searches Civitai or Hugging Face for whole models made from a base model: checkpoints
on Civitai, fine-tunes on Hugging Face (a repository in diffusers' layout is taken whole, else the checkpoint file at
its top; the menu on the card picks another file). The menu next to the source switch picks the base, sorted into the
main model groups (Stable Diffusion, SDXL, FLUX, Qwen-Image, Z-Image, Krea · Ideogram · ERNIE, Anima · Lumina · Pony V7, Wan); the LoRA list
uses the same groups. *Any base model*, the first entry and where *Find models* starts, searches all of Civitai or Hugging Face without a base; the search words narrow it. ControlNets, IP-Adapters, upscalers and LoRAs that Hugging Face also lists as fine-tunes are
left out. *File formats* above the cards explains what bf16, fp8, GGUF, fp32, NF4 and the like mean on a Mac, and how
the import handles each.

The cards are the same as for LoRAs: preview, makers, base, downloads, likes, size and licence. The import's check runs for
each card and adds the memory the model needs; a model too large for this Mac's memory is marked *SSD streaming*
(the orange **!** explains it): it runs streamed from the SSD, slower, at full quality. **Install** puts the model into
the downloads at the top. Adult content is handled as for LoRAs.

### Recommended

![Recommended models](images/screenshots/models_recommended.jpg)

**Recommended** lists tested models, with the smallest Mac they fit on (*Mac with … GB RAM*; for some packages the
smallest Mac they were tested on) compared to this Mac's memory and their download size. A model that needs more memory than the Mac has is marked so:

| Group | Models |
| --- | --- |
| **Base models** | Stable Diffusion 1.5 (+ Inpainting), SD 2.1, SDXL 1.0 (+ Inpainting), SDXL Turbo, SD 3.5 Medium / Large, FLUX.1 schnell (4/8 bit), Chroma1-Flash (fast), Z-Image-Turbo, ERNIE-Image-Turbo, MOSS-Image, Ming-Image 0.2 Design, Fibo 2.0 Edit Turbo, FLUX.2 [klein] 4B / 9B, FLUX.2 [klein] 4B (MLX, 4 bit), Z-Image Turbo (MLX, 4 bit), LTX-2.3 / LTX-2.5 (video) |
| **Community models** | GonzaLomo Chroma, DreamShaper 8, Realistic Vision 5.1, Counterfeit, DreamShaper XL Turbo, Juggernaut XL v9, RealVisXL V5.0, Animagine XL 4.0, NoobAI-XL 1.1, JANKU Illustrious XL, Anima Turbo, NetaYume Lumina v4, MOSS-Image 8-step (DMD) … |
| **Explicit models** | only listed when nudity is allowed in Settings |

Some models need an access token (Settings → Access tokens) or a licence accepted on their Hugging Face page. The
row says so and links to the page. Accepting the licence is up to you; the app never does it for you.

**MLX packages in 4 bit**: *FLUX.2 [klein] 4B (MLX, 4 bit)* and *Z-Image Turbo (MLX, 4 bit)* are ready-made 4-bit
packages from mflux-community (Apache 2.0) for the MLX runtime. They download 4.6 and 5.9 GB instead of the full
models, nothing is converted on the Mac, and they fit a 16 GB Mac. They make pictures from text only, as the tag *Text
to picture only (MLX)* and its **ⓘ** on the card say: Image to image, Inpainting and the AI Canvas do not offer them,
and a job with a picture to start from, a mask, references or a control picture stops with a note. For those, install
the full model next to the package. Intel Macs do not list them. On a Mac mini M4 with 16 GB (MEASUREMENTS 7dk) klein
4B installed in about 50 s and made a 1024 px picture in 49 s (the first one 62 s, with loading), using 7.0 GB at
most; Z-Image Turbo installed in about 55 s and needed 145 s per picture (the first one 155 s), 8.3 GB at most. Per
step they are as fast as the full models on MLX; what they save is the first start: Z-Image Turbo's first picture came
70 s sooner than from the full 16-bit repository.

### Add

![Add a model](images/screenshots/models_add.jpg)

**Add** imports a model or LoRA that is not on the list:

| Source | Input |
| --- | --- |
| **Hugging Face** | repository, e.g. `stabilityai/sdxl-turbo`, optionally one file in it (`.safetensors`, `.gguf`) |
| **Civitai** | the model's page URL (with `modelVersionId` for a specific version); `.safetensors` and `.gguf` files |
| **File** | a `.safetensors`, `.gguf` or `.ckpt` file on the Mac |
| **Folder** | a model folder in diffusers layout, or a model folder of this app. It is used in place and not copied. |

**Check** shows, before anything is downloaded, what the model is (model or LoRA, architecture), the download size, how
much memory it needs, whether it will be compressed, whether its licence has to be accepted first, and the trigger
words of a LoRA. A Hugging Face repository without a complete model (no diffusers layout, only single files such as
GGUF quantizations) answers with the list of its model files and their sizes; a click on a file checks that one.
**Download** (Hugging Face, Civitai) or **Import** (file, folder) then starts it; the name field and the compression
menu next to it are optional.

Qwen-Image 2.1 is marked *Research only* at the check and on its card; the **!** next to it says that its licence
(Qwen Research License) allows research and evaluation only: neither the model nor its pictures may be used
commercially. Downloads from Hugging Face do not use Xet, Hugging Face's newer transfer: with it a download stood
still for 26 minutes on the Mac mini, without it the two MLX packages (9.8 GB) came in 2:14 min (MEASUREMENTS 7dk).

For a Civitai link the check also lists the model's versions: the menu checks another one, and versions this Mac can not run are greyed out with the reason.

**From a Hugging Face page**: a `vulkara://import/hf?repo=owner/name` link (from 0.11.0, e.g. "Use this model"
on Hugging Face once VulKara is listed there) opens Add with the repository filled in; it is checked only when you click Check and downloaded
only when you click Download. If the form already holds something else, VulKara asks before replacing it; while an
import runs, the link is not taken (a note says so). Any other link is ignored.

What happens on import:

- **Names**: without a name of your own, a file import is named after the file, which often tells the variant
  (`flux1-schnell-Q4_K_S`). A file with a generic name (`model.safetensors`, `pytorch_lora_weights.safetensors`,
  `adapter_model.safetensors` …) is named after its Hugging Face repository instead.
- **Files already there**: text encoders, VAEs and other parts that another installed model already has (the same
  file, the same size) are linked or copied from there instead of being downloaded again. A single-file Chroma
  checkpoint, for example, takes FLUX.1's T5 text encoder and VAE.
- **Memory planning**: the importer works out how much memory the model needs at most (*needs about … GB RAM* on its card) and
  compares it with this Mac's memory minus the reserve (Settings → *Memory kept free*). When it does not fit,
  **Compression** stores large parts in 8 or 4 bit; when even that is not enough and the model allows it, the model is
  marked for SSD streaming (see below). A model that still does not fit is marked *Needs more memory than this Mac
  has*, and **Import anyway** imports it all the same.
- **In stages**: before streaming, a model that does not fit beside its text encoder runs in stages: a new prompt is
  encoded with the text encoder alone (the model is not in memory meanwhile), then the model is loaded in 8 bit and
  makes the picture. A prompt from the prompt cache needs neither step. Qwen-Image 2.1 on a 16 GB Mac runs like this:
  about as fast as streamed in 16 bit (1 830 s instead of 1 700–1 860 s at 1024 px with 40 steps), with less memory
  and without reading about 380 GB from the SSD per picture. *Always* under Settings → Engine → *Load large models
  piece by piece from the SSD* streams in 16 bit instead.
- **In 4 bit**: before streaming, a model that does not fit in 16 or 8 bit keeps its denoiser in memory in 4 bit
  (compressed once in a process of its own and cached; the first picture takes a few minutes longer). On the 16 GB
  Mac mini FLUX.1 dev ran at 768 px in 18.9 s per step instead of 34.4 s streamed, FLUX.2 [klein] 9B in 17.0 instead of
  22.3 s, without reading from the SSD; at 1024 px both as fast as streamed. *Always* streams in 16 bit instead.
- **SSD streaming**: a 16 bit model that does not fit into memory can run anyway: its denoiser is written once, block
  by block, into the *SSD streaming cache* (about twice the model's size, in the model's folder or in the folder set in
  Settings), and while a picture is made each block is loaded right before it runs. It is slow, as every step reads the
  whole denoiser from the SSD, but it runs where nothing else fits. A fast internal SSD is much quicker than an external
  disk. When the text encoder alone leaves no room (Qwen-Image 2.1 on a 16 GB Mac), it is compressed once (to 8 bit; to 4 bit only where even that does not fit) and
  cached; the first picture takes several minutes longer for that. On a 16 GB Mac the memory peak of Qwen-Image 2.1 (measured: about 12.3 GB at 768²) comes while a new prompt is encoded, when the 8 bit text encoder is loaded, not while the picture is made (about 10.7 GB); the one-time compression loads the 16 bit weights in a separate process and may use the swap for a while. What the text encoder makes of a prompt is kept on disk (`prompt_cache` in VulKara's data folder, up to 2 GB, the least used go first): the same prompt again, also after a restart, needs no text encoder. GGUF files (and FP8 files, which become GGUF on
  import) stream too: the first time, the file is unpacked into the streaming cache, which takes a few minutes and
  as much disk space as the 16 bit model.
- **MLX hands over to Diffusers**: the MLX runtime can not stream. When it has too little memory for a FLUX.1,
  FLUX.2 [klein] or Z-Image model (e.g. FLUX.1 [dev] on a 16 GB Mac), the job goes on with Diffusers, which streams it
  from the SSD; later jobs on that model go there directly. The job tile says so while it runs, its pictures carry an
  **ⓘ** that shows it when the pointer is on it, and the large view and the history show it as *Note*. Krea 2, which only MLX runs, frees its text encoder
  after reading the prompt on a small Mac: it fits 16 GB, and a new prompt loads the model again. That takes about
  12 seconds, as the 4 bit model is saved once next to it (`mlx_q4` in the model's folder, about 9 GB) on the first
  start, when the disk has room. Z-Image, ERNIE-Image and FLUX.2 [klein] on MLX are saved the same way on their first
  start (`mlx_q8` or `mlx_q4`; Z-Image Turbo 8 bit about 10 GB, klein 4B 4.3 GB): later starts read only that
  (Z-Image Turbo on a Mac mini M4: 10 instead of 30 GB, the first picture 188 instead of 214 seconds).
  A self-imported Qwen-Image 2.1 runs over MLX only where it fits: from 36 GB, in 4 bit, with its text encoder freed
  after the prompt (about 26.5 GB at most with the 3 GB it measurably needs above its plan; computed, not measured).
  On 16, 24 and 32 GB it stays on Diffusers as before,
  and the job says *Too large for MLX on this Mac: continuing with Diffusers*; on a Mac mini M4 with 16 GB a 768 px
  picture with 8 steps took 6:41 min there (MEASUREMENTS 7dk). Over MLX it makes pictures from text; edits with a
  picture stay on Diffusers. A LoRA that MLX can not apply sends the job to Diffusers too (*MLX cannot apply this
  LoRA: continuing with Diffusers*).

  ![Note in the history: made with Diffusers instead of MLX](images/screenshots/history_note.jpg)

### Radar

![Model radar](images/screenshots/models_radar.jpg)

**Radar** shows newly published image models and says for each what VulKara would do with it. It is off until you
switch it on (**Turn on** in the tab, or Settings → Privacy). Then it looks once a week, a few seconds after the start
and never while pictures are made; **Look now** asks at once. It reads public lists only:

- **Hugging Face**: the newest and the trending text-to-image models in diffusers, single-file, GGUF or MLX form.
  LoRAs and adapters are left out; fine-tunes and quantizations of a model are counted on it (*3 derivatives*) instead
  of being listed one by one.
- **Comfy-Org** on Hugging Face: their repositories with a diffusion model.
- **mflux**: the new models in its release notes on GitHub.
- **Civitai**: checkpoints on a base model VulKara does not know yet (one card per base, no mixes of known families;
  without adult content when nudity is not allowed in Settings).

The tab opens with an explain card: what the radar is, the three steps (*Look*, *Check*, *Import*), when it last
looked, **Look now** and a legend of all stages. Below it every model has **one entry**, even when it lies in several
places (at the maker, at Comfy-Org, in mflux or on Civitai; copies by other accounts are only counted, not listed).
An entry shows the name, the stage, *Installed* when you have the model, one sentence on what the stage means for you,
a line of facts (family, licence, number of sources or copies) and the buttons **Info**, **Check** (where it applies)
and **Import…**. A click on the name opens the info as well. **Check** appears only on models that are not yet recommended and whose maker's repository has the Diffusers layout, never on copies; for a recommended model **Import…** fills in the recommended repository. The stages:

| Stage | Meaning |
| --- | --- |
| **Recommended, measured on 16 GB** | in Recommended and measured on a 16 GB Mac |
| **Recommended, tested on 24 GB** | in Recommended, tested on a 24 GB Mac |
| **Family runs, this model untested** | after **Check**: the import would take it; the result has its memory plan |
| **The runtime can run it, VulKara not yet** | a family VulKara does not run yet, or a Comfy-Org or mflux novelty without a VulKara family |
| **Not supported** | after **Check**: the reason the import gave |
| **Unchecked** · family | the tags or the base model name a family, nothing was checked yet |
| **Unknown** | no family can be told |

A name or a tag alone never makes a model "runs": at most *Unchecked*. **Check** (Hugging Face models in the Diffusers
layout, not yet recommended) runs the import's check without downloading anything: it reads the file list and the
headers of the model files (a few small requests) and sets *Family runs* or *Not supported*; the result is kept. When
the check itself fails (no connection, a licence not accepted), the entry shows the error and keeps its stage. Civitai
entries have no check (it would need a download).

**Info** opens a window of its own, like the large view of a picture in the History, not a web page: the name and the
stage, *What does this mean for you?*, *What it is about* (a short text from the model card, read when the window
opens and then kept; the section is missing when it cannot be read), a table of facts, *Where it lies* (every
source with its kind and name, plus the number of copies by other accounts), *Result of the check with VulKara* once
there is one, and the buttons **Check**, **Import…** and **Close**. **Import…** brings the main window to Models →
Add with the model's name filled in; nothing is downloaded until you start the import there. **Check** in the window
checks the entry in the list. A model you installed is marked *Installed*. Entries stay for 60 days. The tab shows when
it last looked. Without a connection the last list stays and the tab says that the last run found no connection. On a
Mac mini M4 the first run took about 4 seconds and found 59 models.

How far the radar looks back: the Hugging Face list of new models holds every text-to-image upload, LoRAs included (about 60 a day in December 2026), so the radar reads about the last 8 days of it, and new GGUF files (few LoRAs) for several weeks. *Recommended, tested on 24 GB* is green like *measured on 16 GB*, but outlined. When you check a model in the list, an open info window of it shows the result at once.

### Updates

![Model updates](images/screenshots/models_updates.jpg)

**Updates** lists installed models, by the name the app shows for them, that have a newer version where they came from; the tab shows how many and when it last checked. It is on by
default (Settings → Privacy) and checks once a day a few seconds after the start and after each import (then only the new model), never while
pictures are made or something is installed; **Check now** asks at once. The first time you open the tab, a note says
what is asked and links to the setting.

- **Hugging Face**: a model counts as updated only when one of its model files has changed in the repository: the
  import (from 0.11.6) records the repository's version and the checksums of the model files, and the check compares
  them. A changed description is no update. Single-file imports from before compare the checksum they recorded,
  unless the file was converted on import (an FP8 file stored as GGUF): its checksum is the converted file's. Such
  imports and older folder imports have nothing to compare and are listed under *Cannot be checked*, as are models in
  a gated repository that answers without a token and pages that were removed.
- **Civitai**: a newer version of the same model (SafeTensor or GGUF), also for a file imported from disk that the
  checksum lookup matched on Civitai.

**Update** imports the newer version like any import (memory plan, compression, the 50 GB rule) under the name
*Name (date)*; the old model stays. Once that import has finished, the old model is no longer offered this version, and VulKara asks whether to remove the old model: OK
moves it to the Trash, Cancel keeps both. **Hide** hides this version; a later one shows again. LoRAs have their own
check on the LoRA page.
