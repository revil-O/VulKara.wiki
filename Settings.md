# Settings

![Settings](images/screenshots/settings.jpg)

### Runtimes

| Runtime | Size | Runs |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0.9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image and Qwen-Image 2.1, Z-Image, GGUF and FP8 files, LoRAs, ControlNet; also the importer, pose detection, photo restoration and the content filter. Qwen-Image 2.1 needs diffusers 0.41: a runtime installed before that says so and gets it with **Update** |
| **MLX** | ~1 GB | FLUX models and Z-Image (as a repository, text to image), usually faster and leaner; Krea 2, Ideogram 4, FLUX 3 Image Klein and Fibo 2.0 for 16 GB Macs; ready-made 4-bit packages of FLUX.2 [klein] 4B and Z-Image Turbo (text to image only); a self-imported Qwen-Image 2.1 from 36 GB (computed, not measured) |
| **ComfyUI** | ~1.5 GB | optional: Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image, Fibo 2.0, Wan video, upscaling |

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

#### App updates

Every 15 minutes, with the same setting and never while pictures are made (and **Check for update** on the Changelog page, or **Check for Update…** in the app menu and the menu bar menu, which opens that page and checks at once) VulKara asks GitHub for its newest
release. When there is a newer one, a card in the corner says so: **Update and restart** downloads it, checks it
(the SHA-256 checksum GitHub lists for the file, the version inside, the Developer ID signature of the VulKara releases
and Gatekeeper) and puts it in place of the app once VulKara has quit; then the new version starts. **What's new** opens
the release notes, **Later** hides the card until the next version. The title row of every page shows the version
(*v0.7.9*, a click opens the Changelog) or, with a newer one, *Update to version … available!*: a click brings the
card back. If something still runs (pictures, downloads, a training, a
runtime install, a picture description or a model export), the card lists it and offers **Update afterwards** (VulKara
updates and restarts as soon as it is done; **Don't wait** takes that back; meanwhile no new work starts) or **Stop and update now** (asks first; a
runtime being installed still finishes). It updates only an app in a folder it may write to (in Applications, not started from the disk image). Installed
with Homebrew? It works the same; `brew upgrade --cask vulkara` does too.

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
- **ComfyUI: load GGUF models piece by piece from the SSD**: on (default). ComfyUI drops a model's text encoder
  once the prompt is encoded when less memory is left than Settings keep free. A ComfyUI model in GGUF (Wan 2.2 14B)
  that does not fit into memory even so keeps only part of itself in memory and reads the rest from its file for each
  step. Pony V7 (Q8_0, 1024 px) now fits on 16 GB without its text encoder and loads whole: 47 s per step instead of
  65 s piece by piece; on 24 GB 44 s (piece by piece it would take 50 s). Models that fit are not affected;
  safetensors are always read whole.
- **Free the memory when idle**: *After 10 min* (default), 5, 30 or 60 min, or *Never*. Without a job for that
  long, the engines free their loaded model, so the memory goes back to other programs; the next picture loads it again.
  Measured with Z-Image Turbo (MLX): the engines held 7.5 GB after a picture and 1.1 GB once freed.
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
- **Play a sound when the queue is finished**: on by default. It plays once the whole queue is done, not after each
  job.

### Remote access

![Settings → Remote access](images/screenshots/settings_remote.jpg)

Open VulKara in a browser on another device in your home network or connected over a VPN — a phone, a tablet, a
second computer — to see the current status of your pictures, to type in and start new ideas while you are out, or to
look through and download finished pictures in the history. Only this Mac does the computing; nothing goes out to the
internet.

- **Allow remote access**: off by default. On, the Mac serves the pages and the line below reads *Serving*.
- **Port**: 8787 by default. If it is taken, the next free one is used; the address shows the port it really got.
- **Encrypted (HTTPS)**: on by default. VulKara makes a small certificate authority of this Mac's own and with it the
  certificate the web UI runs with; the links then begin with https://. Needed for **Share** and **Copy picture** in
  the browser, and the token no longer crosses the network in the clear. Off: plain HTTP.
- **Reachable at**: one link per network the Mac is on, with the access token already in it. Open it on the other
  device; the token is kept there, so it is entered only once. The copy icon on the right of a link copies it (*Copy
  link* while the pointer is on it), and the **QR code** opens the same link when scanned with a phone or tablet
  camera.
- **Certificate for your devices**: open this link once on each device and install the certificate; from then on the
  browser opens the web UI without a warning. On an iPhone or iPad switch it on afterwards under Settings → General →
  About → Certificate Trust Settings; on Android install it under Settings → Security → Encryption & credentials →
  Install a certificate → CA certificate. Until then the browser warns once that the page is not trusted. When the
  Mac gets another address, VulKara makes a new certificate from the same authority, so nothing has to be installed
  again. The certificate is only good for addresses in your local network, never for other websites.
- **Access token**: a random key made the first time remote access is turned on. **Renew token** makes a new one at
  once — the old links stop working and the other devices need the new link.

A browser shows only the pages for generating and watching — Text, Image, Video, Illusion, Inpaint, Pose, LoRA,
Models, History (view, favourite, delete), Favorites, Tips, Changelog. On **Models** it chooses, finds (*Find models*,
*Find LoRAs*) and installs models and LoRAs from *Recommended*, Hugging Face and Civitai; adding files of the Mac,
renaming, exporting and removing stay on the Mac, as do helper models. The other pages that belong on the Mac stay
there (Settings, Training, Enhance, Upscale, Restore, Scans, Develop, Canvas, Hardware, Logs, Licenses, About): a browser cannot change
settings, install runtimes, or reach any file on the Mac other than the pictures it is shown. Each device
keeps its own language, chosen in the browser; the Mac's own language is untouched. In the browser, **Share** opens
the phone's share sheet (WhatsApp, Signal, Telegram, Threema, Mail …) and **Copy picture** is there as well, both
only over HTTPS; with HTTPS switched off the buttons are not shown.

With HTTPS switched off the connection is plain HTTP; then use it only on a network you trust. If the URL can not be
opened on the remote device, allow incoming connections for VulKara in macOS (System Settings → Network → Firewall).

### Privacy

![Settings → Privacy](images/screenshots/settings_privacy.jpg)

Prompts, pictures and paths never leave the Mac, and the usage reports of the libraries (Hugging Face, diffusers,
transformers) are switched off.

What VulKara fetches from the internet, and when: **Hugging Face** and **Civitai** when you find, install or update a
model, LoRA or helper model (Civitai also for the checksum lookup below, if switched on); **GitHub** for the update
check of the app (every 15 minutes) and of its runtimes (daily) and for downloads such as uv, ComfyUI and the face models of Restore; **PyPI**
when a runtime is installed or updated. Each of them sees the Mac's IP address and what is fetched; no prompt, picture
or path is sent, and VulKara has no telemetry.

The app's pages only see pictures in VulKara's own folders (pictures, models, LoRAs), the pictures of the history
and the ones you gave it yourself, chosen in a dialog or dropped onto a field. Other pictures on the Mac stay out of
reach, also for code that might be smuggled into a page. A picture used before stays available; one that was never
chosen shows the message *was not given to the app: choose it again*.

- **Look up files on Civitai by their checksum**: off by default. On, models and LoRAs without a known origin
  (imported from disk) are looked up on Civitai by their SHA-256: their trigger words, a preview picture and the
  licence on the Licenses page. Only the checksum is sent, but it tells Civitai which files are on this Mac. Off,
  enter the page of such a file on the Licenses page yourself.
- **Photo information of developed photos** (no setting): all photo information from the camera, including the GPS location, is kept in the exported photos of Develop. Remove it before sharing a photo if it should not travel along. The originals are never changed.
- **Previews of models and LoRAs** (no setting): at each start VulKara fetches the previews still missing from where the model or LoRA came from (Civitai, or Hugging Face: a picture of the repo or of its model card); no other server is asked, and a source without a picture is not asked again. Pictures from model cards go through the content filter first.
- **Look for app updates every 15 minutes and runtime updates once a day**: on by default; see [Update check](#update-check) and [App updates](#app-updates). Off, **Check now**
  still asks when you want.
- **Look once a day for newer versions of installed models**: on by default; see [Updates](Models#updates). It asks Hugging
  Face for the repository and Civitai for the model ID of each model installed from there: they see which models you
  have, nothing else is sent (no checksums, no file names). The Hugging Face token is only sent when a repository
  refuses the request without it.
- **Look once a week for newly published models**: off by default; see [Radar](Models#radar). It reads the public lists of
  Hugging Face, Civitai and GitHub (mflux); nothing about you or your models is sent. **Check** on a card asks Hugging
  Face about that one model.
- **Prompt cache**: prompts encoded before are kept on this Mac (at most 2 GB, the least recently used go first), so
  a prompt used again needs no text encoder, also after a restart (Diffusers, and MLX models that load their text
  encoder only for new prompts on small Macs). The row shows its size; **Clear** removes it.

### Access tokens

Tokens for **Hugging Face** (models with a licence to accept, such as FLUX.1 dev and SD 3.5) and **Civitai**
(downloads that need an account). They are stored encrypted with the macOS keychain. A stored token is never shown
again; it can only be replaced or removed. A Civitai download link copied with `?token=…` in it is fine to paste:
VulKara takes the token out before the link is used, shown or kept.

All settings are kept across restarts.
