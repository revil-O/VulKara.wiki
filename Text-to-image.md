# Text to image

![Text to image](images/screenshots/text.jpg)

Describe the picture in the prompt field and press **Generate** (or ⌘↩). Results appear below the prompt as tiles. A
running job shows its progress on its tile, and a waiting job shows its place in line. Click a tile to open it in the
[large view](The-large-view#18-the-large-view).

- **×** in the corner of a tile takes it out of the list (the picture stays in the history); on a running job it
  cancels it. Cancelled and failed jobs are removed the same way.
- A job tile shows the essentials. The pointer on its **ⓘ** opens all details: the full prompt, size, steps and seed,
  a note on how it was made, and the whole error of a failed job.
- An **ⓘ** on a picture opens its note the same way, for example when it was made with Diffusers instead of MLX.
- **Fast (8 steps)** (FLUX.1 [dev] and its fine-tunes, below Steps): the picture in 8 instead of 20–50 steps, with
  alimama's Turbo-Alpha LoRA, at its card's guidance 3.5; steps and guidance are set by the option. On a 16 GB Mac mini
  a 1024 px picture took 4:18 instead of 11:04 min (28 steps); the composition changes, the quality holds. The LoRA is
  downloaded once into your LoRAs with the button next to the option (694 MB, the FLUX.1 [dev] non-commercial licence).
- **Prompt upsampler** (FLUX 3 Image Klein, Text to image, next to Generate): FLUX 3 is trained on full scene
  descriptions; the upsampler, Black Forest Labs' own (4 bit, MLX), first writes one from your prompt – subject,
  setting, light, camera, colours. A prompt that already is a full description goes as written, and so does the
  prompt of an edit with a picture. It is downloaded once (5.7 GB) with the button next to the option or on the
  Models page (Helper models); it is loaded only for the prompt (about 30 s) and freed again, and the description it
  wrote becomes the picture's note.

  ![Text to image with FLUX 3: the Prompt upsampler option next to Generate](images/screenshots/generate_upsampler.jpg)

- **Prompt enhancer** (ERNIE-Image, Text to image, next to Generate): the same option for ERNIE-Image runs Baidu's own
  enhancer (Ministral 3 3B, 16 bit, 7.7 GB downloaded once), which rewrites a short prompt into a rich description; with
  it off the prompt goes as written. The description becomes the picture's note; on a 16 GB Mac the image model is
  unloaded while the enhancer writes. It writes English, whatever the prompt's language; about
  a minute on an M2.

- **EU AI label** (next to Generate): puts the European Commission's icon for AI content into the lower right corner
  of each picture, visibly. *AI GENERATED* for pictures made from a prompt (Text, Illusion), *AI MODIFIED* where a
  picture of yours is changed (Image, Inpaint), or the round *AI*. **Auto tone** takes the black icon on a light corner
  and the white one on a dark corner; *Dark* and *Light* fix it. Sizes small, medium and large; **Subtle** is the
  icon at 50 % transparency. A preview shows the chosen icon. It is put in once the content filter passed the picture;
  every picture carries the note in its file anyway. Not for videos.
- A labelled picture keeps a copy without the label (in the hidden folder `.unlabelled` next to it). Used as the input
  of Image, Inpaint, Enhance, Upscale or Restore, that copy is taken, so the new picture gets one label instead of the
  old one showing through. Moving a history entry with its files to the Trash moves the copy too.

  ![The label switch](images/screenshots/ai_label.jpg)

  ![The details of a job, opened by the pointer on its ⓘ](images/screenshots/job_details.jpg)

| Setting | Range | What it does |
| --- | --- | --- |
| **Model** | installed image models | The model decides most of the look. See [Switching the model](#switching-the-model) for what changes with it. |
| **Style** | 20 styles in 4 groups | Wraps the prompt in a style template, see [Styles](Styles#4-styles). |
| **Size** | 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 | Each tile shows its proportions. The size is chosen to match the number of pixels the model was trained for. Width and height can also be chosen directly. |
| **Steps** | 1–80 | More steps give more detail, up to a point. 20–30 suits most models; turbo models need 4–8, and more only take longer. |
| **Guidance** | 0–20, in steps of 0.1 | How closely the picture follows the prompt. The ruler above the slider marks 0, 5, 10, 15 and 20. SDXL works best at 5–7, SD 1.5 at 7–9, FLUX at 3–4. |
| **Control** | None, Pose, Depth, Edges, Line art, Scribble, Tile | Guides the composition with a control picture, see below. Only shown when the model supports it. |
| **Sampler** | depends on the family | The method that removes noise step by step. *Default* is the model's own. The second list sets the noise schedule (Karras, Exponential, Beta); it is off while the sampler is *Default*. |
| **Seed** | number or empty | The same seed with the same settings gives the same picture. Empty means random; the dice button sets it back to random. |
| **Seeds** (several pictures) | Counting up or Each one random | Counting up: the pictures take the seed, then seed + 1, + 2 … Each one random: every picture its own random seed. The history keeps each picture's seed, so Generate again makes exactly that picture. |
| **Pictures** | 1–20 | How many pictures are made, each with its own seed. |
| **LoRAs** | up to 3 | Add-ons that teach the model a style, person or object, each with its own weight (−2 to 2; the − and + next to it step it by a tenth, also on a phone). Only LoRAs of the model's family are offered. |
| **Not in the picture** | text | The negative prompt: what should not appear. Only shown when the model supports one. |

### Refine faces (SD 1.5, SDXL)

SD 1.5 and SDXL often paint small faces blurred or distorted (full-body pictures, groups, streets). With **Refine
faces** on, each of the four largest faces is painted again after the picture: the part around it at the picture's
full size, with the same model, prompt and seed at **Strength** 40 % (20–60 %), and put back with a soft edge. A
face that already fills much of the picture (a portrait) stays as it is; the job's note says how many faces were
refined. The face finder (YuNet, MIT, 0.2 MB) is downloaded once; no other model is needed and the memory stays as
for the picture itself.

On a 16 GB Mac mini each face took about 10–25 s with SD 1.5 and 40–70 s with SDXL (MEASUREMENTS 7cf). In a crowd a
tiny face is painted together with its head, so a blurred passer-by may become someone else. Only for SD 1.5 and SDXL
models on the Diffusers engine, on Text to image and Image to image.

![Refine faces](images/screenshots/generate_face_detail.jpg)

### Switching the model

The first model of a page brings its own steps, guidance and size. After that, choosing another model keeps the
settings, so that models can be compared with the same ones:

- **Steps, guidance, seed and size** stay as they are. When they differ from what the new model suggests, an orange
  **!** appears above the sliders next to **Model defaults**: the pointer on it shows the suggestion (*This model
  suggests 4 steps and guidance 0, 1024×1024*), and the button sets it.
- **Where the suggestion comes from**: when a model's card names them, the steps, guidance, sampler, sigma schedule
  and negative prompt of its maker are read on import and become the model's own defaults; the hint then names the
  sampler too (*Its maker recommends the sampler DPM++ SDE Karras.*), and **Model defaults** sets it with the rest. A
  model whose card says nothing keeps the values VulKara holds for its family.
- **Values the model is not made for** get an orange **!** next to *Steps* or *Guidance*, with a button that sets
  the model's own value: steps more than twice what a distilled model is made for (*Made for 4 steps: more take
  longer without a better picture.*), guidance on a model that has none (FLUX.1 [schnell], a distilled FLUX.2
  [klein]), and guidance above 1 on a model made without it (SDXL Turbo, Z-Image-Turbo, Chroma1-Flash), where every
  step runs twice. On the Canvas the **!** shows next to *Steps*.
- Only a **size** the new model can not compute changes, to the nearest one it can in the same proportions (SD 1.5 goes
  up to 768 px). Back on a model that can, the size chosen before returns, unless you changed it in between.
- **Sampler**: the chosen sampler stays chosen. A model that does not have it runs with its default; an orange **!**
  next to *Sampler* says so when the pointer is on it. Switching back brings it back.
- **Only the maker's samplers**: when a model's card names the samplers its maker runs it with, the list shows only
  those, with *Default* (the recommended one) first; an (i) next to *Sampler* says so. A card that names none keeps the
  full list.
- What the new model can not take goes: LoRAs of another family and a control type it does not have. A model's own
  negative prompt is filled in only when the field is empty.
- A model the app recognised but can not run yet says so on the page before anything is sent.

### Control pictures (ControlNet)

**Control** keeps the composition of a control picture:

![A pose drawn in the Pose editor (left) and the SDXL picture made with it (right)](images/controlnet_example.jpg)


| Kind | Control picture | SD 1.5 | SDXL | SD 3.5 M | SD 3.5 L | FLUX.1 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| Pose | a skeleton from the [Pose editor](Pose-editor#11-pose-editor), or a photo whose pose is detected | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> |
| Depth | a depth map, or a photo whose depth is estimated | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> |
| Edges (Canny) | white edges on black, or a photo whose edges are traced | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> |
| Line art | a line drawing, or a photo turned into one | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> |
| Scribble | a rough sketch, or a photo reduced to one | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> |
| Tile | a picture whose content is kept while details are repainted | | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | | <img src="images/icons/check.svg" width="14" height="14" alt="yes"> | |

- Leave **It is a photo: prepare it first** on when the control picture is a normal photo. Switch it off when the
  control picture is already a skeleton, depth map or edge picture.
- **Depth model** (with Depth and a photo): *Small* (fast, the default) or *Base* (finer edges: hair, plants, thin poles; 0.2 s, downloaded once, 390 MB, non-commercial licence).
- **Weight** (0–2) sets how strictly the result follows the control picture.
- The control model is downloaded the first time it is used.

### Text and layouts (MOSS-Image)

MOSS-Image renders text (English and Chinese): write it in quotes, with line breaks where they belong. A layout fixes
where things go: the prompt is then the JSON that ComfyUI's *MOSS-Image Layout Prompt* node writes, with a caption of
the whole picture and one item per box. A box is `[top, left, bottom, right]` in pixels from the centre of the picture
(a 768 px poster runs from −384 to 384); an item is `text` (with the text to render), `object` or `character`:

```json
{"summary":{"caption":"A poster for a bakery, warm morning light, clean typography"},
 "items":[{"label":"text","caption":"headline in bold serif letters","text":"FRESH BREAD","bbox":[-340,-300,-220,300]},
          {"label":"object","caption":"a round loaf of sourdough bread on a wooden board","bbox":[-150,-250,250,250]},
          {"label":"text","caption":"small caption line","text":"baked every morning","bbox":[300,-200,360,200]}],
 "bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

Paste it as the prompt: the picture follows the boxes. Image to image and LoRAs work as with other models (ComfyUI
maps a LoRA's layers onto the fused model files).

### Design and text (Ming-Image)

Ming-Image 0.2 Design (inclusionAI, MIT) is made for design: posters, product pictures, UI drafts and text in pictures.
Put each word to render in quotes and say what it is (headline, subline, button) and how it looks. It runs on ComfyUI
with the maker's settings, 12 steps and guidance 1 (so no negative prompt), at 1024 px on Macs with 16 or 24 GB and at
2048 px from 32 GB. On a Mac mini M4 with 16 GB a picture at 1024 px takes about 7 minutes (about 21.5 s per step);
there its text encoder (12.8 GB) may use the swap while it reads a new prompt, which the card shows with an orange **!**
and the job notes. The same prompt again is quicker. Image to image works: at strength 0.5 it keeps the photo's layout
and changes light and season, at 0.8 it paints a new scene in the same layout. LoRAs are not offered for Ming-Image:
its LoRAs cannot be told apart from Z-Image's.

An image part you import yourself (a GGUF file, Comfy-Org's bf16 or int8 file) is recognised as Ming-Image and gets
the text encoder and VAE from Comfy-Org's repository. Ming files an earlier VulKara took for Z-Image are sorted to
Ming-Image at the next start: the text encoder and VAE are downloaded before their first picture, and the Z-Image
parts the model no longer needs go to the Trash.
