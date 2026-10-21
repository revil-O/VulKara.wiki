# Settings

![Settings](images/screenshots/settings.jpg)

### Runtimes

| Runtime | Size | Runs |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0.9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image and Qwen-Image 2.1, Z-Image, GGUF and FP8 files, LoRAs, ControlNet; also the importer, pose detection, photo restoration and the content filter. Qwen-Image 2.1 needs diffusers 0.41: a runtime installed before that says so and gets it with **Update** |
| **MLX** | ~1 GB | FLUX models and Z-Image (as a repository, text to image), usually faster and leaner; Krea 2 and Ideogram 4 |
| **ComfyUI** | ~1.5 GB | optional: Anima, Wan video, upscaling |

Each runtime is a separate Python environment in the runtimes folder. **Update** installs it again with the packages
this VulKara version was tested with — every package at a fixed version, so a new release of one of them can not
break it; this also mends a runtime that got a broken package. After an app update, VulKara does this by itself at
the first start when the new version brings another set. **Remove** deletes the runtime; the models stay where they
are.

#### Update check

Once a day (Settings → Privacy, on by default), a few seconds after the start and never while something is generated or installed, VulKara asks
pypi.org and GitHub for newer versions of each installed runtime's key part: diffusers for Diffusers, mflux for
MLX, ComfyUI itself for ComfyUI. **Check now** asks at once; the last result is kept and shown when the page opens.

- *Update available: diffusers 0.41.0 → 0.42.1*: **Update** installs that version. A small dot on the Settings
  icon says that there is one.
- *Up to date (…)*: nothing to do.
- An update only goes as far as the versions this VulKara version was tested with. A newer release is mentioned (*…
  is released; this VulKara version uses …*) and comes with an app update, once it has been tested.
- *could not check*: no connection or the server did not answer; nothing is wrong with the runtime.

No token is sent and nothing about your files; only the public version lists are read.

### Folders

| Folder | Default | Note |
| --- | --- | --- |
| Models | `~/VulKara/models` | |
| LoRAs | `~/VulKara/loras` | |
| Pictures and videos | `~/VulKara/images` | New results go here; earlier ones stay where they are. |
| History | app data folder | A new folder gets a copy of the current history. |
| Helper models | `~/VulKara` | ControlNets, pose and depth detection, content filter; downloaded when first needed. |
| Runtimes | app data folder | After a change, the runtimes are installed again in the new folder. |
| SSD streaming cache | in each model's folder | The blocks of models loaded piece by piece from the SSD (about twice the model's size). One folder per model is made here. On a fast internal SSD streaming is quicker than on an external disk. |

All folders can be on an external drive. **Choose** opens the macOS folder dialog, the only way to set a folder;
**Default** returns to the standard folder.

### Engine

- **Preferred runtime**: for models that both Diffusers and MLX can run. The choices are Automatic, Diffusers and
  MLX.
- **Compression of imported models**: When needed, Never, 8 bit or 4 bit. This applies to new imports.
- **Memory kept free for other apps**: 0 means automatic (20 %, at least 4 GB).
- **Load large models piece by piece from the SSD**: *When needed* (default), *Always* or *Never*. Lets models run
  that do not fit into memory, at lower speed; see [SSD streaming](Models#add). Where the blocks go is set under Folders →
  *SSD streaming cache*.
- **Step caching**: *Off* (default), *Light* or *Strong*. Steps that barely change the picture reuse the step before
  instead of being computed in full; a streamed model does not even read those blocks from the SSD. FLUX.1 [dev]
  with 28 steps: *Light* reuses about 5 steps (about 1.2× faster, the picture practically the same), *Strong* about
  15 (about 2× faster, the same picture with slightly fewer fine details). It works for FLUX.1 models with the
  Diffusers runtime; diffusers' cache does not know the blocks of FLUX.2, Qwen-Image 2.1 and Z-Image, and SD 1.x, SDXL
  and Chroma are computed in full anyway, so for them the setting changes nothing (the log says so). A result made with reused
  steps says so in its note (how many of how many).

![Settings → Engine](images/screenshots/settings_engine.jpg)

Changed folders and engine settings reach the engines before the next job: they are started again then, so the next
model is loaded anew.

### Appearance

**Light or dark**: *System* (the default) follows the setting of macOS and switches with it; *Light* and *Dark* keep
the app in that mode. The large-view windows switch along. The splash stays dark in both. The screenshots in this
guide show the light mode.

**Language**: *System* (the default) takes the first of English, German, Spanish and Portuguese (Brazil, Portugal) in macOS's list of
languages (System Settings → General → Language & Region), else English; or choose one of them. The app changes at
once, in every window, without a restart. Model, LoRA and sampler names, prompts, the logs, the problem report and
the engines' error messages stay English. Numbers take the language's decimal mark; with *System*, dates follow
macOS's region.

### Content

- **Allow nudity in results**: off by default. Off, results showing nudity are not displayed, and LoRAs and preview
  pictures for adults are left out of the lists. Independent of this switch, sexual content involving minors is
  always refused. See [Content rules](Content-rules#21-content-rules).
- **Sound when a job is done**: on by default.

### Privacy

![Settings → Privacy](images/screenshots/settings_privacy.jpg)

Prompts, pictures and paths never leave the Mac, and the usage reports of the libraries (Hugging Face, diffusers,
transformers) are switched off.

The app's pages only see pictures in VulKara's own folders (pictures, models, LoRAs), the pictures of the history
and the ones you gave it yourself, chosen in a dialog or dropped onto a field. Other pictures on the Mac stay out of
reach, also for code that might be smuggled into a page. A picture used before stays available; one that was never
chosen shows the message *was not given to the app: choose it again*.

- **Look up files on Civitai by their checksum**: off by default. On, models and LoRAs without a known origin
  (imported from disk) are looked up on Civitai by their SHA-256: their trigger words, a preview picture and the
  licence on the Licenses page. Only the checksum is sent, but it tells Civitai which files are on this Mac. Off,
  enter the page of such a file on the Licenses page yourself.
- **Look for runtime updates once a day**: on by default; see [Update check](#update-check). Off, **Check now**
  still asks when you want.

### Access tokens

Tokens for **Hugging Face** (models with a licence to accept, such as FLUX.1 dev and SD 3.5) and **Civitai**
(downloads that need an account). They are stored encrypted with the macOS keychain. A stored token is never shown
again; it can only be replaced or removed. A Civitai download link copied with `?token=…` in it is fine to paste:
VulKara takes the token out before the link is used, shown or kept.

All settings are kept across restarts.
