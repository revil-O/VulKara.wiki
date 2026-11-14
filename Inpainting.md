# Inpainting

![Inpainting](images/screenshots/inpaint.jpg)

Repaints one part of a picture and keeps the rest.

1. Choose the picture.
2. **Paint** over the part that is to change. **Erase** takes paint away. **Size** sets the brush (1–30 % of the
   shorter side of the picture). The arrow button undoes the last step, and the bin removes all paint. A thin
   white-and-black line around the orange shows the edge of the mask on light and dark pictures alike.
3. Describe what should appear in the painted part, or leave the prompt empty to just remove something.
4. **Change** (default 100 %): lower values keep more of what is there.

![Select subject](images/screenshots/inpaint_select.jpg)

**Select subject** finds the subject of the picture (a person, an animal, an object in front) with Apple Vision on
this Mac, without a download, and adds it to the mask: under a second, a few seconds the first time after a start.
**Select by click** selects what you click with SAM 2.1, the selection tool of the Enhance page (install it there
first): a click adds, ⌥-click takes away, and the selection is made again from all clicks of the row. Both add to what
is painted; **Paint** and **Erase** work on top of it as usual, and the arrow button takes back one selection or click
at a time. A picture without a clear subject (a landscape) gets a message instead; then paint the mask or select by
click. Both work while a job runs, and neither is offered in the remote web UI.

![Several subjects, one taken out](images/screenshots/inpaint_subjects.jpg)

With **several subjects** (bottles, plates, people standing apart) each one gets its own outline and **Select subject**
stays on: a click on a subject takes it out of the selection, another click brings it back; one taken out keeps a
dotted outline, and the arrow button takes back one such click at a time. **Paint**, **Erase** or **Select by click**
end it; **Select subject** turns it on again while the subject selection is the last step. People sitting close
together are often found as one subject; then select one of them by click. **Select by click** takes the whole thing
first (a whole person, not just the face you clicked); a click on the same spot again takes a smaller part of it (the
upper body, then the face), and once more the whole again. This works the same on the Enhance page.

![Remove](images/screenshots/inpaint_remove.jpg)

**Repaint | Remove**: **Remove** takes the painted object out without a prompt or a picture model; its place is filled
from the surroundings.

- **Fast**: LaMa, about a second on the CPU; best for small objects on a calm background.
- **Thorough**: RORem, a model trained to remove objects (Apache-2.0, 6.5 GB, downloaded once after a question). About
  25 s with loading and 9 GB of memory on a Mac mini with 16 GB; it frees the loaded picture model first. It paints
  plausible background into large areas.
- **Auto** (default): with ObjectClear downloaded always **With shadows**: on 28 pictures with buildings and streets LaMa and RORem left the dark shadow under cars even when the car was small (MEASUREMENTS 7cb). Without ObjectClear: LaMa below 15 % of the picture, RORem above. Without RORem, Auto fills large areas with LaMa too.
- **With shadows**: ObjectClear, a model trained to remove an object together with its shadow and reflection (7.3 GB,
  downloaded once after a question). Paint the object: a shadow on the floor or a darker reflection that touches it
  goes with it; paint a light reflection too. Beyond the painted part it only replaces what it makes lighter, such as
  a shadow. People that Apple Vision finds and that you did not paint stay as they are (up to four, mostly those in front). A person right beside the object can still be blurred: ObjectClear paints the soft edge of the painted part from its own smaller picture; use Thorough or Compare there. Now and then, mostly with a loosely painted mask, ObjectClear paints the object again instead of removing it; VulKara notices that and fills the part again as Auto does without ObjectClear (the job's note says so). Faces of other people stay as they are when the face detector of Restore is downloaded and finds them; a
  face whose eyes, nose or mouth you paint over counts as painted. About 1–1.5 min per picture including loading and about 8 GB of memory on a Mac mini with 16 GB; it frees
  the loaded picture model first. Use it when a dark patch or a mirror image stays with the other methods; for pictures
  without a shadow it brings nothing over Thorough. Its licence (S-Lab License 1.0) allows non-commercial use only.
- **Compare**: one picture with each method on this Mac (Fast, and Thorough and With shadows when downloaded), side by
  side in the results, to keep the best. Every method makes something up now and then, more often on large areas: a
  table that goes on where it ended, an object that was never there. Removing one object at a time helps too.
  **Remove again** is not offered after Compare: open the picture you keep and go on from there.

The painted part is grown by 1.5 % of the picture's longer side, its colours are matched to the surroundings and it is
blended in softly; outside it the picture stays as it is. A shadow of the object goes only when it is painted too, or
with **With shadows**. **Remove again** removes once more in the last result with the same mask, for leftovers. In the
remote web UI RORem and ObjectClear can only be downloaded on the Mac.

Models that can inpaint are SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] and Fibo
2.0. *SDXL Inpainting* (in the recommended models) is trained for it and blends new parts in cleanly, about 1½ minutes
per picture on a Mac mini with 16 GB; FLUX.2 [klein] 4B takes about 2 minutes and paints the most detail; *FLUX.1 Fill [dev]* (also recommended, needs a Hugging Face token) blends in best, about 13–14 minutes. With FLUX.1 [dev] or [schnell] the page notes that a faint outline of the painted part can stay. With an empty
prompt the painted part is removed: LaMa fills it from its surroundings first and the model only refines that
(**Change** at most 40 %), so nothing new is invented there. Fibo 2.0 repaints the painted part as the prompt says (*a small red cabin*)
and ignores **Change**; outside the mask the picture stays pixel for pixel.
