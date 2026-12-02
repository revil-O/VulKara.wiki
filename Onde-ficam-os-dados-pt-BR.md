# Onde ficam os dados

| O quê | Onde |
| --- | --- |
| Ajustes (incluindo as regras e predefinições próprias de Restaurar), posição da janela, entradas, pastas de trabalho do treinamento | `~/Library/Application Support/VulKara` |
| Tokens de acesso (criptografados) | `…/VulKara/tokens.json` |
| Resultados do radar e da verificação de atualizações, a lista de modelos base do Civitai e a cópia dos modelos recomendados para o radar | `…/VulKara/model-radar.json`, `…/VulKara/model-updates.json`, `…/VulKara/radar-enums.json`, `…/VulKara/curated_models.json` |
| Registros | `…/VulKara/logs/session-<date>_<time>.log`, um por início, os últimos 10 mantidos (no máximo 5 MB cada) |
| Histórico | `…/VulKara/history/entries.jsonl`, ou a pasta definida em Ajustes |
| Runtimes | `…/VulKara/runtimes`, ou a pasta definida em Ajustes |
| Modelos, LoRAs, modelos auxiliares, resultados | `~/VulKara/…`, ou as pastas definidas em Ajustes |
| Manifesto de um modelo ou LoRA, nome no app, licença, texto da página de origem | `model.json` / `lora.json`, `licence.json`, `info.json` na pasta dele; `*.json.bak` depois que a verificação única no início o alterou |
| Cache do streaming do SSD | `stream_cache` na pasta do modelo, ou uma pasta por modelo na pasta definida em Ajustes |

O histórico é um arquivo de texto com uma linha por tarefa; os favoritos ficam guardados nele. As imagens são arquivos
PNG normais e os vídeos, arquivos MP4, marcados como gerados por IA nos metadados.
