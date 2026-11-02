# Troubleshooting

| Problem | What helps |
| --- | --- |
| *No runtime installed yet* | Settings → Runtimes → install Diffusers. |
| A runtime install fails | Look at Logs. Check the network, then use **Update** to install again. Installs run one after the other; wait for a running install to finish. |
| Something else goes wrong | Logs → **Report a problem**: choose the session, read the log (personal data replaced by `****`) and open a GitHub issue with it. |
| *No model for this page is installed yet* | Each page needs a suitable model: Image to image needs one with img2img, Video a Wan model, Illusion SDXL or SD 1.5. |
| A download needs a token / licence | Settings → Access tokens; accept the licence on the model's Hugging Face page. |
| Very slow, or the Mac is swapping | Use a smaller or compressed model (4 bit), close other apps, set *Memory kept free*, or switch on SSD streaming. |
| A result is not shown | The content check blocked it; the job says why. Without *Allow nudity*, any nudity is blocked. |
| The first job of a kind takes long | The model is loaded into memory, and helper models (ControlNet, filter, pose) are downloaded the first time. |
| Video or Upscale missing | They need the ComfyUI runtime. |
| The LoRA description is missing | The LoRA has no known source page, or Civitai needs a token for it. |
| *The LoRA … does not fit this … model* | It was made for another model or sub-base (e.g. FLUX.2 [klein] 9B instead of 4B). Choose a model of its family; the Models page shows which one it is for. |
| *Could not tell which model this LoRA was trained for* | Its file names no known model type. Import it from its Civitai or Hugging Face page, where the source tells the base model. |
| *… needs diffusers 0.41 or newer* (Qwen-Image 2.1) | Settings → Runtimes → **Update** for the Diffusers runtime. |
| *Only … GB are free on the models disk* | Models and LoRAs are installed with at least 50 GB free: free space on that disk, or choose another models folder in Settings. |
| *… does not fit into this Mac's memory; streaming it from the SSD needs … GB free disk space* | Free space on that disk, or choose another *SSD streaming cache* folder in Settings. |
| *Only … GB of memory free for the planned … GB …: macOS moves other programs to the swap, the picture is usually as fast* | Other apps or another engine hold a few GB. Nothing to do; the picture stays as fast while idle apps go to the swap (measured up to 10 GB short on a 24 GB Mac; on 16 GB the strong note comes from 4 GB short). |
| *Only … GB of memory free for the planned … GB …: this picture may take many times longer* | Other apps or another engine hold the memory. Close them or wait until their job is done, then start the picture again. |
| The Restore AI step is refused | A guard rail stopped it (the job says which): paint the damage more precisely, raise *Allowed change* a little, or switch off the face check for a photo without faces. |
| macOS will not open the app the first time | System Settings → Privacy & Security → **Open Anyway** (only for builds that were not notarized). |
