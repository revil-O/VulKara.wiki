# Hardware, Logs, Changelog, Licenses, About

![Hardware](images/screenshots/hardware.jpg)

- **Hardware**: this Mac as the engines see it. The chip with its performance and efficiency cores, the unified
  memory and the share of it Metal lets one process use (the GPU budget, about three quarters), the GPU cores, a
  **resource monitor** (the memory VulKara and its engines hold, what the system uses, the CPU and the GPU as its driver reports it, the swap on the SSD, every two seconds),
  the SSD streaming caches with the room left on their disk, and the **guard rails** from Settings → Engine: memory
  kept free, SSD streaming, step caching, preferred runtime. **Copy info** puts all of it on the clipboard, for a bug
  report.
  **Benchmark** measures one model on this Mac: choose it, a size (its own, 512, 768 or 1024 px) and one to three
  pictures, then **Measure**. The pictures run through the queue with the model's own steps, guidance and sampler and
  the same prompt and seed for every model; the first one also loads the model. **New prompt per picture** adds a number to the prompt of each picture, so
  every one encodes its prompt as a changed prompt does; without it the pictures after the first take the encoded
  prompt from the cache. The table shows the seconds per step, the
  whole picture (the first one with loading), the most memory VulKara with its engines (as macOS counts it, with what
  the GPU holds) and the system used, and the swap the picture
  added (marked from 0.5 GB: memory ran short and every step is slower), and in a column of its own the
  phases the engine went through (handing over to Diffusers, preparing SSD streaming, quantizing, loading, generating),
  each with its time; a percentage that counts up stays one line. *Bit size* shows what each part of the model ran in
  (transformer 8 bit, text encoder 4 bit, a GGUF type such as Q8_0, streamed from the SSD). The (i) badges tell the
  limits: MLX counts most of its loading in *Generating*, Diffusers lists only the parts its memory plan counts. What
  had to be read again while the picture was made shows too: under *Memory* how much the Mac read from its disks and
  back from the swap, and among the phases the time the steps waited for blocks of a model streamed from the SSD.
  *Engine at most* is the engine's own peak for the picture (as macOS counts it for the engine's processes) beside what its memory plan expected (*planned*); more than 0.5 GB over the plan is marked. Before each picture the engines hold their plan against the memory free at that moment: MLX decodes the picture in tiles when it would not fit in one piece (no visible difference), and a picture still short of memory says in its job how much was free.
  Each run is a block of its own with size and bit size, time, memory and phases side by side. **Stop** (or Cancel in
  the job bar) stops all pictures of the benchmark; stopped runs leave the list, as they measured nothing whole. **Copy as table** puts the runs on the clipboard as a Markdown table with the chip and its
  memory. Each run notes the app version and the code state it was built from (commit, + for uncommitted changes, build
  time), so runs of different versions stay apart. The pictures are kept in the history.
  **Monitor** (app menu VulKara → Monitor, or the VulKara icon in the menu bar) opens a small window with the running
  job: model, size, steps, progress, seconds per step, time left, and the memory VulKara and its engines hold (with
  the GPU's share) against the job's own memory plan, with its peak and the swap it added. On the Mac the measurements
  were made on (Mac mini M4, 16 GB) it also compares the time per picture and the peak with the measured figures of the
  model (docs/MEASUREMENTS.md), at its standard settings only. Green is under it, orange more than 10 % over it, red
  more than 25 %; between jobs nothing is compared. Below: this Mac's CPU and GPU with the last minutes, memory, swap
  and the SSD streaming cache.

  ![Monitor](images/screenshots/monitor.jpg)

- **Logs**: what the engines and installers report, each line with date and time. Finished downloads show their size
  and speed. **Copy all** copies the lines of this session as they are. Every start of VulKara writes a log file
  of its own (`~/Library/Application Support/VulKara/logs/session-2026-10-11_14-02-37.log`, the date and time of the
  start); the last 10 are kept, older ones are deleted at the next start. A session's file stops at 5 MB with a
  note; the page still shows all lines. The single `vulkara.log` of earlier versions is split into session files
  once.
- **Changelog**: what changed from version to version, newest first; the installed version is marked. The small icons
  at the bottom of the navigation are, in two rows, Settings, Logs, Changelog, Licenses and About.

  ![Changelog](images/screenshots/changelog.jpg)

<table>
<tr>
<td><img src="images/screenshots/licenses.jpg" alt="Licenses"></td>
<td><img src="images/screenshots/about.jpg" alt="About"></td>
</tr>
</table>

- **Licenses**: for every known model, its licence and whether the model and its pictures may be used commercially
  (*Yes*, *With conditions*, *No*), the software in the app and the runtimes, and the VulKara licence.
  **Installed** lists the models and LoRAs on this Mac. Models of the list get its entry. For all others the app reads
  the licence where they came from: the permissions of the makers on Civitai, or the licence in the Hugging Face model
  card. A file without a known origin is looked up on Civitai by its checksum, or by a folder named like its Hugging
  Face repository (`owner_repo_SD1`). If that finds nothing, **Name its page** takes a Civitai or Hugging Face link.
  The licence of the base model (for example CreativeML Open RAIL-M for SD 1.5) is added, and *Model* and *Pictures*
  show the stricter of the two. What was read is kept as `licence.json` in the model's folder: it goes to the Trash
  with the model and comes back with it. **Check again** reads all of them anew.
- **About**: version, this Mac by its name (for example *Mac mini (2024) · Apple M4 · 16 GB*) and macOS, what runs where, the licence requirements of the models, and the content measures described
  below.

### Reporting a problem

**Report a problem** on the Logs page (also linked under *Licence and support* on the About page) prepares a log
for a GitHub issue. Nothing leaves the Mac unless you post it yourself.

<table>
<tr>
<td width="50%"><img src="images/screenshots/report_sessions.jpg" alt="Choosing the session"></td>
<td width="50%"><img src="images/screenshots/report_log.jpg" alt="The log, checked for personal data"></td>
</tr>
</table>

1. **Choose the session** in which the problem happened. The list shows the last 10 with the day, the time from
   start to the last line, the number of lines, how many lines tell of an error (*error*, *failed*, *Traceback*),
   and which one is *This session*. The newest earlier session with errors is chosen to begin with.
2. **Read the log.** **Show log** shows it with personal data replaced by `****`, and a summary of what was hidden
   (for example *Hidden: 41 paths, 2 tokens, 3 prompts and texts*). Hidden are: your user name and home folder
   (shown as `~`), the Mac's name, the names of your disks and of your own folders, picture and video file names,
   prompts, negative prompts, captions, notes, titles and descriptions, access tokens and keys, the queries of links,
   e-mail, IP and MAC addresses and IDs. Model and LoRA names, the app's own folders (`models`, `loras`, `runtimes`,
   …), checksums and error messages stay, because they show what went wrong. Read it anyway before you post it: an
   issue is public.
3. **Copy** puts the log on the clipboard with a short header (VulKara version, macOS version, the Mac's model with
   chip and memory). **Open GitHub issue** copies the same and opens a new issue of VulKara in the browser, with a
   title and a short text to fill in; paste the log below it (⌘V). A GitHub issue takes about 65,000 characters: for
   a longer log, the newest lines are copied for the issue and the dialog says how many earlier lines were left
   out. **Other session** goes back to the list, **Close** ends.
