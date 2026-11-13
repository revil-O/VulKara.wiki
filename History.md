# History

![History](images/screenshots/history.jpg)

Every finished job, newest first, with all its settings. A picture that is no longer where it was saved (another
drive, a moved folder) is found again by its name in the history's `pictures` folder or the pictures folder; the
history then keeps the new path (results and favourites; the file before is kept as `entries.jsonl.before-repair-<date>`).

- **Search** finds words in prompts, model names and labels.
- **Select**: click selects one entry, ⌘-click adds or removes one, ⇧-click selects a range, ⌘A selects all and
  Esc clears the selection.
- **Open**: double-click, ↩ or Space opens the large view.
- **⌫** moves the selected entries **to the Trash**, files included, after a confirmation.

The panel of a single entry shows the picture large (up to half the window wide; a portrait picture only as high as a square one), and below it, in the left third, all its
buttons one under the other: **Favourite**, **Save as**, **Show in Finder**, **Share** and **Copy picture** for each picture, then
the three buttons of the entry. Beside them, behind a line, are the settings, then the prompt and the negative prompt under headings of their own. They stay
there while the large view is open. **Run time** tells how long the job ran, loading included, and its seconds per step
(entries from 0.7.10 on): a picture much slower than the ones before stands out.

- **Use these settings** puts prompt, model, style, size, seed, LoRAs and all other settings back into the page the
  job came from. The model is found again even when its folder has moved.
- **Remove entry** takes the entry out of the history; the files stay.
- **Move to Trash** removes the entry and moves its files to the macOS Trash.

**Share** opens macOS's share menu: Mail, Messages, AirDrop and every app that offers itself there, such as WhatsApp
or Telegram. **Copy picture** puts the picture on the clipboard, to paste it into any app, also Signal or Threema.

The history is kept in its own folder, which can be changed in Settings.

### Favorites

![Favorites](images/screenshots/favorites.jpg)

Every picture has a small **heart** in its upper left corner, in the results of the pages and in the history. It
shows when the pointer is over the picture; a click marks the picture as a favourite and the heart stays, filled.
Another click takes the mark away. When a job made several pictures, each one is marked on its own; in the panel of
the history every picture has its own **Favourite** button.

The **Favorites** page, an entry of its own in the *Library* of the navigation rail, shows only the marked pictures, newest first, and works like the history:
search, selection, the large view and the panel are the same. A picture whose heart is cleared leaves the page.
The marks are kept with the history, so a removed entry takes its favourites with it.
