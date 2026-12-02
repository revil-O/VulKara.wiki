# Where the data is

| What | Where |
| --- | --- |
| Settings (including the own Restore rules and templates), window position, inputs, training work folders | `~/Library/Application Support/VulKara` |
| Access tokens (encrypted) | `…/VulKara/tokens.json` |
| Results of the radar and the update check, the radar's list of Civitai base models and its copy of the recommended models | `…/VulKara/model-radar.json`, `…/VulKara/model-updates.json`, `…/VulKara/radar-enums.json`, `…/VulKara/curated_models.json` |
| Logs | `…/VulKara/logs/session-<date>_<time>.log`, one per start, the last 10 kept (5 MB each at most) |
| History | `…/VulKara/history/entries.jsonl`, or the folder set in Settings |
| Runtimes | `…/VulKara/runtimes`, or the folder set in Settings |
| Models, LoRAs, helper models, results | `~/VulKara/…`, or the folders set in Settings |
| A model's or LoRA's manifest, name in the app, licence, source page text | `model.json` / `lora.json`, `licence.json`, `info.json` in its folder; `*.json.bak` after the one-time check at start changed it |
| SSD streaming cache | `stream_cache` in the model's folder, or a folder per model in the folder set in Settings |

The history is a text file with one line per job; favourites are kept in it. Pictures are normal PNG files and videos
MP4 files, marked as AI-generated in their metadata.
