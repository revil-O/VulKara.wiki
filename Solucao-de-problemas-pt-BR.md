# Solução de problemas

| Problema | O que ajuda |
| --- | --- |
| *Nenhum runtime instalado ainda* | Ajustes → Runtimes → instale o Diffusers. |
| A instalação de um runtime falha | Veja em Registros. Confira a rede e use **Atualizar** para instalar de novo. As instalações são feitas uma depois da outra; espere uma instalação em andamento terminar. |
| Outra coisa dá errado | Registros → **Relatar um problema**: escolha a sessão, leia o registro (dados pessoais substituídos por `****`) e abra uma issue no GitHub com ele. |
| *Ainda não há nenhum modelo instalado para esta página* | Cada página precisa de um modelo adequado: Imagem para imagem precisa de um com img2img, Vídeo de um modelo Wan, Ilusão de SDXL ou SD 1.5. |
| Um download exige um token / uma licença | Ajustes → Tokens de acesso; aceite a licença na página do modelo no Hugging Face. |
| Muito lento, ou o Mac está usando swap | Use um modelo menor ou comprimido (4 bits), feche outros apps, ajuste *Memória mantida livre* ou ative o streaming do SSD. |
| Um resultado não é mostrado | A verificação de conteúdo o bloqueou; a tarefa diz por quê. Sem *Permitir nudez*, qualquer nudez é bloqueada. |
| A primeira tarefa de um tipo demora | O modelo é carregado na memória, e os modelos auxiliares (ControlNet, filtro, pose) são baixados na primeira vez. |
| Vídeo ou Ampliar não aparecem | Eles precisam do runtime ComfyUI. |
| A descrição da LoRA não aparece | A LoRA não tem página de origem conhecida, ou o Civitai exige um token para ela. |
| *The LoRA … does not fit this … model* | Ela foi feita para outro modelo ou outra sub-base (por ex., FLUX.2 [klein] 9B em vez de 4B). Escolha um modelo da família dela; a página Modelos mostra para qual ela é. |
| *Could not tell which model this LoRA was trained for* | O arquivo dela não cita nenhum tipo de modelo conhecido. Importe-a pela página dela no Civitai ou no Hugging Face, onde a origem informa o modelo base. |
| *… needs diffusers 0.41 or newer* (Qwen-Image 2.1) | Ajustes → Runtimes → **Atualizar** no runtime Diffusers. |
| *… does not fit into this Mac's memory; streaming it from the SSD needs … GB free disk space* | Libere espaço nesse disco ou escolha outra pasta de *Cache do streaming do SSD* em Ajustes. |
| *Only … GB of memory free for the planned … GB …: macOS moves other programs to the swap, the picture is usually as fast* | Outros apps ou outro motor ocupam alguns GB. Nada a fazer: a imagem continua igual de rápida, apps inativos vão para o swap (medido até 10 GB de falta num Mac de 24 GB; em 16 GB o aviso forte vem a partir de 4 GB). |
| *Only … GB of memory free for the planned … GB …: this picture may take many times longer* | Outros apps ou outro motor ocupam a memória. Feche-os ou espere o trabalho deles terminar e inicie a imagem de novo. |
| A etapa de IA de Restaurar é recusada | Um limite de segurança a parou (a tarefa diz qual): pinte o dano com mais precisão, aumente um pouco a *Alteração permitida* ou desative a verificação de rostos para uma foto sem rostos. |
| O macOS não abre o app na primeira vez | Ajustes do Sistema → Privacidade e Segurança → **Abrir Mesmo Assim** (só para builds que não foram notarizadas). |
