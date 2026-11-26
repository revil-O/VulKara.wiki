# LoRAs

![LoRAs](images/screenshots/lora.jpg)

A LoRA is a small add-on (usually 20–400 MB) that teaches a model a style, a character or an object. The LoRA page
shows all installed LoRAs, sorted by family (SD 1.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, FLUX 3, Krea 2 …). You can filter them by
family and search their names, trigger words and categories.

**The panel of a LoRA:**

- **Name**: the pencil gives the LoRA a name of its own in the app, see [Names in the app](Models#names-in-the-app).
- **Trigger words**: words that switch the LoRA on in the prompt. The panel shows where they come from (*from
  Civitai*, *from the training data*, *edited by you*). Click a word to copy it, **×** removes it and **+ add** adds
  one.
- **Category**: your own grouping, used by the search.
- **From its page**: what the LoRA's makers wrote on Civitai or Hugging Face: description, tags, version notes,
  licence and commercial use. It is read once, cached, and can be refreshed with the arrow button.
- **A newer version**: for a LoRA from Civitai, the page says when newer versions for the same base are there (it asks Civitai once per session); **Install** puts one beside the LoRA, with the version in its name.
- **Recommended settings**: strength, steps, guidance, sampler and clip skip, as given by the makers or worked out
  from their example pictures.
- **Prompts of its makers**: example prompts. **Try it** opens them in the strength comparison.
- **How to use it**: a short guide to getting good results with this LoRA.
- **Training data**: what the LoRA was trained on (resolution, pictures, epochs, steps, learning rate) and the tags
  used most often. Click a tag to add it as a trigger word.

### Compare strengths

![Compare strengths](images/screenshots/lora_compare.jpg)

**Compare strengths** (the tab at the top, or the button in the panel of a LoRA) makes the same picture with the same
seed at several LoRA strengths, for example `0, 0.5, 1` (0 = without the LoRA, up to 8 values between −2 and 3). A
**second LoRA** of the same family can be compared at the same time. **Model** offers the installed models the LoRA
fits; steps, guidance and size are the model's own. **Put them into the prompt** adds the trigger words, and an empty
seed means one random seed for the whole comparison. This shows quickly how strong a LoRA should be.

To use a LoRA, add it in the **LoRAs** section of a generate page and put its trigger word into the prompt.

### Which model a LoRA belongs to

A LoRA only works with the kind of model it was trained for. VulKara works this out when a LoRA is imported:

1. from its **structure**, the names and sizes of its layers;
2. where the layers leave a choice, or tell nothing, from its **metadata** (what the training tool wrote into the
   file);
3. then from its **source**: the base model Civitai names, or the `base_model` of a Hugging Face repository.

A LoRA that none of these tells is refused with a message; it is never filed as SDXL just in case. Where a family has
models of different sizes, the sub-base is kept as well: FLUX.2 [klein] 4B, [klein] 9B and FLUX.2 [dev] LoRAs are
kept apart (their layers have other sizes), and so are Wan 5B and 14B. The generate pages offer only LoRAs that fit the
chosen model.

When a LoRA is loaded, the engine also counts how many of its layers found their place in the model. Below 90 % the
job stops with a clear message (*The LoRA … does not fit this … model: only 62 % of its layers (…) found their place*)
instead of making a picture with a half-applied LoRA.

**Which LoRA files load**: LoRA, LoCon and DoRA files in the formats of the common trainers: kohya / OneTrainer,
ai-toolkit, diffusers / SimpleTuner and files saved by ComfyUI. Files in names the runtime does not read itself are
converted when they are loaded: FLUX.1 and Chroma LoRAs in ComfyUI's original block names, peft dumps, SDXL LoRAs of
ai-toolkit (`lora_transformer_`), files with mixed name styles, Qwen-Image 2.1 LoRAs of ai-toolkit (their fused MLP
layer is split in two) and Z-Image LoRAs in ComfyUI's or kohya's names (their fused attention layer is split in three;
with the MLX runtime as well, which also refuses a Z-Image LoRA below 90 %). LyCORIS **LoKr** and **LoHa** files are not supported yet with the Diffusers runtime: such a
LoRA stops the job with *LoKr/LoHa LoRAs are not supported yet*.

LoRAs of families the app can not run yet (for example HiDream, Lumina 2, HunyuanVideo) are shown on this page
and on the Models page under their family, but no generate page offers them.

Once, at the first start of a version with a better detection, VulKara checks all installed LoRAs and models again
(this needs the Diffusers runtime and waits for it otherwise). A LoRA filed under the wrong family or without its
sub-base, a Chroma checkpoint that was filed as FLUX.1, or a Z-Image LoRA whose label still says that no model can use
it, is corrected; each changed manifest is kept next to it as
`lora.json.bak` or `model.json.bak`. The changes are listed in the log.

### Bake LoRAs into a new model

**Bake into a new model …** (on the LoRA page, in the overview of a LoRA and next to *Compare strengths*, and on the
Training page when a LoRA is ready) makes a model of its own out of a base model and one or more LoRAs with their
strength. The new model needs no LoRA any more, works like any other model, and appears under Models with the LoRAs'
trigger words; when it is used, these words are put into the prompt as the LoRAs would have done it. Its card names
the base and the LoRAs it was made of. The base stays as it is.

- The new model is as large as its base (SD 1.5 about 2 GB, SDXL about 7 GB). Unchanged parts of a diffusers base
  (the text encoders, when no LoRA changes them) are linked instead of copied where the disk allows it.
- Baking needs about the base's size in free memory; the loaded model is unloaded for it, and the queue has to be
  empty. On a Mac with 16 GB SD 1.5 and SDXL fit; FLUX.2 [klein] 4B (about 10 GB) only with little else open. A
  model that does not fit is refused before anything is loaded, with the memory it needs.
- Compressed models (GGUF, FP8, NF4, Q4/Q8 files) can not take a LoRA baked in, nor can ComfyUI models: the list
  shows them greyed out with the reason. Import the base unquantized first.
- On an M2, baking a LoRA into SD 1.5 took 12 s; the baked model gives the same pictures as the base with the LoRA
  (mean difference 3.5 of 255, rounding at 16 bit).

**Export as one file**: the file icon on the card of a baked model (and of any SD 1.x or SDXL model in folder layout)
writes it as one `.safetensors` checkpoint in the original layout, where you choose. Other apps (ComfyUI, Automatic1111,
Forge) load it like any downloaded checkpoint. The queue has to be empty; an SDXL model needs about 7 GB of memory
and disk for it.
