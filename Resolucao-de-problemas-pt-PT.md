# Resolução de problemas

| Problema | O que ajuda |
| --- | --- |
| *Ainda não há nenhum runtime instalado* | Definições → Runtimes → instale o Diffusers. |
| A instalação de um runtime falha | Consulte os Registos. Verifique a rede e utilize **Atualizar** para reinstalar. As instalações são feitas uma após a outra; aguarde que termine uma instalação em curso. |
| Outra coisa corre mal | Registos → **Comunicar um problema**: escolha a sessão, leia o registo (dados pessoais substituídos por `****`) e abra uma issue no GitHub com ele. |
| *Ainda não há nenhum modelo instalado para esta página* | Cada página precisa de um modelo adequado: Imagem para imagem precisa de um com img2img, Vídeo de um modelo Wan, Ilusão de SDXL ou SD 1.5. |
| Uma transferência exige um token / uma licença | Definições → Tokens de acesso; aceite a licença na página do modelo no Hugging Face. |
| Muito lento, ou o Mac está a usar swap | Utilize um modelo menor ou comprimido (4 bits), feche outras apps, ajuste *Memória mantida livre* ou ative o streaming do SSD. |
| Um resultado não é mostrado | A verificação de conteúdo bloqueou-o; a tarefa indica o motivo. Sem *Permitir nudez*, qualquer nudez é bloqueada. |
| A primeira tarefa de um tipo demora | O modelo é carregado na memória, e os modelos auxiliares (ControlNet, filtro, pose) são transferidos na primeira vez. |
| Vídeo ou Ampliar não aparecem | Precisam do runtime ComfyUI. |
| A descrição da LoRA não aparece | A LoRA não tem página de origem conhecida, ou o Civitai exige um token para ela. |
| *The LoRA … does not fit this … model* | Foi feita para outro modelo ou outra sub-base (por ex., FLUX.2 [klein] 9B em vez de 4B). Escolha um modelo da respetiva família; a página Modelos mostra a qual se destina. |
| *Could not tell which model this LoRA was trained for* | O respetivo ficheiro não refere nenhum tipo de modelo conhecido. Importe-a através da respetiva página no Civitai ou no Hugging Face, onde a origem indica o modelo base. |
| *… needs diffusers 0.41 or newer* (Qwen-Image 2.1) | Definições → Runtimes → **Atualizar** no runtime Diffusers. |
| *… does not fit into this Mac's memory; streaming it from the SSD needs … GB free disk space* | Liberte espaço nesse disco ou escolha outra pasta de *Cache do streaming do SSD* nas Definições. |
| *Only … GB of memory free for the planned … GB …: macOS moves other programs to the swap, the picture is usually as fast* | Outras apps ou outro motor ocupam alguns GB. Nada a fazer: a imagem continua igual de rápida, as apps inativas vão para o swap (medido até 10 GB em falta num Mac de 24 GB; em 16 GB o aviso forte surge a partir de 4 GB). |
| *Only … GB of memory free for the planned … GB …: this picture may take many times longer* | Outras apps ou outro motor ocupam a memória. Feche-as ou aguarde que o trabalho termine e inicie a imagem novamente. |
| A etapa de IA de Restaurar é recusada | Um limite de segurança parou-a (a tarefa indica qual): pinte o dano com mais precisão, aumente um pouco a *Alteração permitida* ou desative a verificação de rostos para uma foto sem rostos. |
| O macOS não abre a app na primeira vez | Definições do Sistema → Privacidade e segurança → **Abrir mesmo assim** (só para builds que não foram notarizadas). |
