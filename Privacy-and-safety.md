# Privacy and safety

## Offline by design

Prompts, pictures, paths and settings never leave the Mac. The network is used for downloads only:

- the runtimes (Python packages from PyPI, ComfyUI from GitHub, with fixed checksums for the parts the app installs
  itself),
- models and LoRAs from Hugging Face and Civitai, with your access tokens where needed (kept in the macOS keychain),
- helper models at fixed commits and SHA-256 checksums,
- the descriptions of LoRAs (their pages), and, if you allow it, a daily look for app and runtime updates (the public release lists on GitHub and PyPI).

The libraries' usage reports are switched off. Looking up files on Civitai by their checksum (to find a LoRA's
origin) is an opt-in setting, off by default.

![Privacy settings](images/screenshots/settings_privacy.jpg)

## Pages only see the pictures they were given

The app's pages can show and use only pictures in the app's own folders, results from the history, and files you chose
in a dialog or dropped onto a page. Code smuggled into a page could not read the other pictures on the Mac.

## ComfyUI is locked

The optional ComfyUI runtime listens only on the Mac and only accepts requests carrying a random key the app makes at
each start; other programs and web pages in a browser are refused.

## Remote access (web UI)

Off by default. When you turn on **Settings → Remote access**, VulKara serves its pages to a browser on your local
network, so you can generate and watch from a phone or tablet. It is built to stay safe:

- **Behind a token.** A random access token guards every data request; without it the server answers nothing. The
  token is made on this Mac, carried once in the link (and the QR code), then kept in the other device's browser.
  **Renew token** replaces it at once, and the old links stop working.
- **Only this Mac serves it**, and only on the local network: nothing is exposed to the internet, and no prompt,
  picture or path leaves the Mac any more than it does in the app.
- **A browser can do less than the app.** Only the pages for generating and watching are reachable; it cannot change
  settings, install models or runtimes, open file dialogs, or reach any file on the Mac other than the pictures it is
  shown.
- **Encrypted by default.** The connection is HTTPS with a certificate authority made on this Mac and kept there (its
  private key never leaves it). Each device installs that authority's certificate once, from a link in the settings.
  That authority can vouch only for addresses in the local network (and `.local` names), never for another website.
  With HTTPS switched off the connection is plain HTTP; then use it only on a network you trust. On an open or shared
  network, leave remote access off.

The [Remote access settings](Settings#remote-access) show the link, the QR code and the token. For developers:
[Architecture → Remote access](Architecture#remote-access-optional).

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
