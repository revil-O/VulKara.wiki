# Wo die Daten liegen

| Was | Wo |
| --- | --- |
| Einstellungen (einschließlich der eigenen Restaurieren-Regeln und -Vorlagen), Fensterposition, Eingaben, Arbeitsordner des Trainings | `~/Library/Application Support/VulKara` |
| Zugriffstoken (verschlüsselt) | `…/VulKara/tokens.json` |
| Ergebnisse von Radar und Update-Prüfung, die Liste der Civitai-Basismodelle und die Kopie der empfohlenen Modelle für das Radar | `…/VulKara/model-radar.json`, `…/VulKara/model-updates.json`, `…/VulKara/radar-enums.json`, `…/VulKara/curated_models.json` |
| Protokolle | `…/VulKara/logs/session-<date>_<time>.log`, eines pro Start, die letzten 10 werden behalten (je höchstens 5 MB) |
| Verlauf | `…/VulKara/history/entries.jsonl` oder der in den Einstellungen festgelegte Ordner |
| Runtimes | `…/VulKara/runtimes` oder der in den Einstellungen festgelegte Ordner |
| Modelle, LoRAs, Hilfsmodelle, Ergebnisse | `~/VulKara/…` oder die in den Einstellungen festgelegten Ordner |
| Manifest, Name in der App, Lizenz und Text der Quellseite eines Modells oder einer LoRA | `model.json` / `lora.json`, `licence.json`, `info.json` in seinem Ordner; `*.json.bak`, nachdem die einmalige Prüfung beim Start es geändert hat |
| Cache für SSD-Streaming | `stream_cache` im Ordner des Modells oder ein Ordner pro Modell in dem in den Einstellungen festgelegten Ordner |

Der Verlauf ist eine Textdatei mit einer Zeile pro Auftrag; die Favoriten werden darin gespeichert. Bilder sind normale
PNG-Dateien und Videos MP4-Dateien, in ihren Metadaten als KI-generiert gekennzeichnet.
