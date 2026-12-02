# Onde ficam os dados

| O quê | Onde |
| --- | --- |
| Definições (incluindo as regras e predefinições próprias de Restaurar), posição da janela, entradas, pastas de trabalho do treino | `~/Library/Application Support/VulKara` |
| Tokens de acesso (encriptados) | `…/VulKara/tokens.json` |
| Resultados do radar e da verificação de atualizações, a lista de modelos base do Civitai e a cópia dos modelos recomendados para o radar | `…/VulKara/model-radar.json`, `…/VulKara/model-updates.json`, `…/VulKara/radar-enums.json`, `…/VulKara/curated_models.json` |
| Registos | `…/VulKara/logs/session-<date>_<time>.log`, um por arranque, os últimos 10 mantidos (no máximo 5 MB cada) |
| Histórico | `…/VulKara/history/entries.jsonl`, ou a pasta definida nas Definições |
| Runtimes | `…/VulKara/runtimes`, ou a pasta definida nas Definições |
| Modelos, LoRAs, modelos auxiliares, resultados | `~/VulKara/…`, ou as pastas definidas nas Definições |
| Manifesto de um modelo ou LoRA, nome na app, licença, texto da página de origem | `model.json` / `lora.json`, `licence.json`, `info.json` na respetiva pasta; `*.json.bak` depois de a verificação única no arranque o ter alterado |
| Cache do streaming do SSD | `stream_cache` na pasta do modelo, ou uma pasta por modelo na pasta definida nas Definições |

O histórico é um ficheiro de texto com uma linha por tarefa; os favoritos ficam guardados nele. As imagens são
ficheiros PNG normais e os vídeos, ficheiros MP4, marcados como gerados por IA nos metadados.
