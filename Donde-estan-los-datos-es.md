# Dónde están los datos

| Qué | Dónde |
| --- | --- |
| Ajustes (incluidas las reglas y plantillas propias de Restaurar), posición de la ventana, entradas, carpetas de trabajo del entrenamiento | `~/Library/Application Support/VulKara` |
| Tokens de acceso (cifrados) | `…/VulKara/tokens.json` |
| Resultados del radar y de la comprobación de actualizaciones, la lista de modelos base de Civitai y la copia de los modelos recomendados para el radar | `…/VulKara/model-radar.json`, `…/VulKara/model-updates.json`, `…/VulKara/radar-enums.json`, `…/VulKara/curated_models.json` |
| Registros | `…/VulKara/logs/session-<date>_<time>.log`, uno por inicio, se conservan los 10 últimos (5 MB cada uno como máximo) |
| Historial | `…/VulKara/history/entries.jsonl`, o la carpeta establecida en Ajustes |
| Runtimes | `…/VulKara/runtimes`, o la carpeta establecida en Ajustes |
| Modelos, LoRAs, modelos auxiliares, resultados | `~/VulKara/…`, o las carpetas establecidas en Ajustes |
| Manifiesto de un modelo o una LoRA, nombre en la app, licencia, texto de la página de origen | `model.json` / `lora.json`, `licence.json`, `info.json` en su carpeta; `*.json.bak` si la comprobación única al inicio lo modificó |
| Caché del streaming desde el SSD | `stream_cache` en la carpeta del modelo, o una carpeta por modelo en la carpeta establecida en Ajustes |

El historial es un archivo de texto con una línea por tarea; los favoritos se guardan en él. Las imágenes son archivos
PNG normales y los vídeos archivos MP4, marcados como generados por IA en sus metadatos.
