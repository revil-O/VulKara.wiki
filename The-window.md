# The window

| Part | What it does |
| --- | --- |
| **Navigation rail** (left) | Groups the pages, each group in a tint of its own: *Start*; *Create* (new pictures): Text, Image, Canvas, Video, Illusion; *Edit* (a picture you have): Inpaint, Enhance, Upscale, Restore, Scans, Develop; *Tools*: Pose, LoRA, Training; *Library*: Models, History, Favorites, Tips. In a window too low for them, the rail gets wider and shows the groups in two columns. The icons at the bottom open Settings, Logs, Changelog, Licenses and About. |
| **Work area** (middle) | The input of the page (prompt, picture, canvas) and, below it, the results of this page. A result whose file was deleted or moved shows as *File missing*; <img src="images/icons/x.svg" width="14" height="14" alt="×"> removes it from the list. |
| **Settings panel** (right) | Model, style, size and everything else that shapes the result. |
| **ⓘ** and **!** | Small orange badges whose text opens when the pointer is on them: **ⓘ** (a ring) is plain information, **!** (filled) tells that the app does something differently from the standard, e.g. values that differ from the model's suggestion or a model that runs streamed from the SSD. |
| **Job bar** (bottom) | The running job: progress, time left, seconds per step, and **Cancel**. Four chips show what the Mac is doing: the memory VulKara and its engines hold, the CPU and the GPU as level meters, and the SSD streaming caches with the room left on their disk (orange below 20 GB). A click on them opens **Hardware**. **Queue** opens the list of all jobs. |

Pages stay alive when you switch between them. A half-written prompt is still there when you come back, and so is a
canvas or a pose. Each generate page also remembers its settings after a restart.

### The queue

- Jobs run **one at a time**, in the order they were added. You can add more jobs while one is running.
- **Pictures** > 1 adds one job per picture. The seeds count up from the chosen seed, or from a random one, so every
  picture of a series can be made again.
- In the queue panel, **Cancel** stops the running job and **Remove** takes a waiting or finished job out of the list.
  **Clear finished** empties the list of finished jobs.
- When the last waiting job is done, the Mac plays a short sound. You can switch this off in Settings → Content →
  *Play a sound when the queue is finished*.
- No job starts while a LoRA is training.
- Closing the window does not stop the jobs: VulKara keeps running with its icon in the menu bar (the running job,
  its progress and how many wait; **Open VulKara**, **Monitor**, **Check for Update…**, **Settings**). **Quit VulKara** (⌘Q, or in the menu bar
  menu) ends it and its engines; with remote access on, the remote web UI stays reachable until then, and the menu
  bar menu says so. **Settings…** in the app menu has ⌘, .
