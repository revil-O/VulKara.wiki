# Privacy and safety

## Offline by design

Prompts, pictures, paths and settings never leave the Mac. The network is used for downloads only:

- the runtimes (Python packages from PyPI, ComfyUI from GitHub, with fixed checksums for the parts the app installs
  itself),
- models and LoRAs from Hugging Face and Civitai, with your access tokens where needed (kept in the macOS keychain),
- helper models at fixed commits and SHA-256 checksums,
- the descriptions of LoRAs (their pages), and, if you allow it, a daily look for runtime updates.

The libraries' usage reports are switched off. Looking up files on Civitai by their checksum (to find a LoRA's
origin) is an opt-in setting, off by default.

![Privacy settings](images/screenshots/settings_privacy.jpg)

## Pages only see the pictures they were given

The app's pages can show and use only pictures in the app's own folders, results from the history, and files you chose
in a dialog or dropped onto a page. Code smuggled into a page could not read the other pictures on the Mac.

## ComfyUI is locked

The optional ComfyUI runtime listens only on the Mac and only accepts requests carrying a random key the app makes at
each start; other programs and web pages in a browser are refused.

## Content protection

- **Prompt check**: prompts that combine sexual terms with terms for minors, or ask for real people in explicit
  scenes, are refused before a model sees them, in English and German, also when written with tricks.
- **Consent**: a picture of a person used as input asks whether the person agreed.
- **Result filter**: every result is checked for nudity and, together with an age estimate, for minors before it is
  shown. A result the filter does not pass (or can not check) is not shown and is deleted.
- **Safe mode** hides all nudity; explicit content for adults can be allowed in Settings → Content.

Details: [Content rules](Content-rules).

## Marked as AI-generated

Every picture and video carries a machine-readable note in its file (XMP / C2PA-style metadata, the MP4 comment).
The **EU AI label** puts the European Commission's icon for AI content visibly into the picture: *AI GENERATED* for
pictures made from a prompt, *AI MODIFIED* for changed photos, in black or white, three sizes, optionally subtle.

![EU AI label](images/screenshots/ai_label.jpg)

## Licences

Models → Recommended and the Licenses page show for every model whether the model and its pictures may be used
commercially. CodeFormer (Restore's face model) is for non-commercial use only and is marked as such.

![Licenses](images/screenshots/licenses.jpg)

For developers: [Security and privacy in the developer guide](Developer-guide#security-and-privacy).
