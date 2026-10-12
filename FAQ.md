# FAQ

**Does VulKara send my pictures or prompts anywhere?**
No. Everything is computed on the Mac. The network is used to download runtimes, models, helper models and LoRA
descriptions only. See [Privacy and safety](Privacy-and-safety).

**Does it run on an Intel Mac, Windows or Linux?**
No. It needs Apple silicon (M1 or newer): the models run on the Apple GPU through Metal.

**Which model should I start with?**
On 16 GB: *DreamShaper XL v2 Turbo* for fast pictures, *FLUX.2 [klein] 4B* for prompts in plain sentences and for
editing. On 8 GB: *Stable Diffusion 1.5*. Models → Recommended shows what fits your Mac.

**Why is a large model slow on my Mac?**
It is probably streamed from the SSD because it does not fit into the memory. That keeps the full quality but costs
time. A streaming cache on the internal SSD is about three times faster than on a USB SSD. See
[Memory and hardware](Memory-and-hardware).

**The first picture of a model takes long.**
The first start loads the model and, where it is compressed, writes the compressed weights to a cache. The next
pictures start much faster.

**Can I use models and LoRAs I already have?**
Yes: Models → Add → File or Folder imports them in place (with a link, nothing is copied). Single checkpoints,
diffusers folders, GGUF files and ComfyUI files are recognised. LoRAs are checked against the model family.

**Can I use a LoRA with any model?**
Only with models of its family (and sub-base, e.g. FLUX.2 [klein] 4B or 9B). The LoRA page says which models a LoRA
fits and refuses the others with the reason.

**Why was a result not shown?**
The content filter did not pass it, or could not check it. The job says why. In safe mode every nude picture is held
back. See [Content rules](Content-rules).

**FLUX.1 [dev] "needs about 23 GB RAM" on my 16 GB Mac.**
GGUF models stream from the SSD like 16-bit ones (after 0.4.15); the first picture unpacks the file
into the streaming cache once. Keep the streaming cache on the internal SSD (Settings → Folders).

**A model says it was imported on another Mac.**
Its folder was copied from a Mac with other memory. Import it again on this Mac (Models → *Import again*, which needs
its original file or its Hugging Face or Civitai page) or remove it. See [Memory and hardware](Memory-and-hardware).

**How do I report a problem?**
Logs → **Report a problem**: choose the session in which it happened, read the log (your user, disk and folder
names, picture names, prompts, tokens and addresses are replaced by `****`), then **Open GitHub issue** and paste it.
VulKara keeps the logs of the last 10 starts. Nothing leaves the Mac unless you post it.

**What does the icon in the corner of a picture mean?**
That is the EU icon for AI content, put in when *EU AI label* is switched on next to Generate. Every picture also
carries a note in its file.

**Restore made my photo look worse.**
Check whether the photo came from an app that saved it with an HDR profile; VulKara converts every profile to sRGB
since 0.4.15. Use **Preview** and the compare slider to set the strengths for each photo; a scan of the original works
better than one already processed by other tools. See [Restore](Restore).

**Can I export a baked model to ComfyUI or Automatic1111?**
Yes, for SD 1.x and SDXL: the file icon on the model's card writes one `.safetensors` checkpoint. See [LoRAs](LoRAs).

**macOS says the app can not be opened.**
Releases from 0.4.15 on are notarized and open after the usual question. An older one: open System Settings →
Privacy & Security and click **Open Anyway** next to the message about VulKara. Needed once.

**Where are my pictures?**
In `~/VulKara/images` unless you chose another folder; every picture is also in History. See
[Where the data is](Where-the-data-is).

More: [Troubleshooting](Troubleshooting).
