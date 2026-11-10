# Hardware, Registros, Novidades, Licenças, Sobre

![Hardware](images/screenshots/pt-BR/hardware.jpg)

- **Hardware**: este Mac como os motores o veem. O chip com seus núcleos de desempenho e de eficiência, a memória
  unificada e a parte dela que o Metal deixa um processo usar (o orçamento da GPU, cerca de três quartos), os núcleos
  da GPU, um **monitor de recursos** (a memória que o VulKara e seus motores ocupam, o que o sistema usa, a CPU e a GPU como o driver dela informa, o swap no SSD, a cada dois segundos),
  os caches do streaming do SSD com o espaço livre no disco deles e os **limites de segurança** de Ajustes → Motor:
  memória mantida livre, streaming do SSD, cache de passos, runtime preferido. **Copiar informações** coloca tudo isso na
  área de transferência, para um relatório de bug.
  **Benchmark** mede um modelo neste Mac: escolha o modelo, um tamanho (o dele, 512, 768 ou 1024 px) e de uma a três
  imagens, depois **Medir**. As imagens passam pela fila com os passos, a orientação e o sampler do modelo e o mesmo
  prompt e a mesma seed para todos os modelos; a primeira também carrega o modelo. **Prompt novo por imagem** adiciona um número ao prompt de cada imagem, para que
  cada uma codifique seu prompt como um prompt alterado; sem isso, as imagens depois da primeira pegam o prompt
  codificado do cache. A tabela mostra os segundos por
  passo, a imagem inteira (a primeira com o carregamento), a memória máxima do VulKara com seus motores (como o macOS a
  conta, com o que a GPU ocupa) e do sistema e o swap que a
  imagem adicionou (destacado a partir de 0,5 GB: a memória ficou curta e cada passo fica mais lento), e numa coluna própria as
  etapas pelas quais o motor passou (troca para Diffusers, preparação do streaming do SSD, quantização, carregamento,
  geração), cada uma com seu tempo; uma porcentagem que sobe fica numa só linha. *Bits* mostra em que tamanho cada parte
  do modelo rodou (transformer 8 bits, codificador de texto 4 bits, um tipo GGUF como Q8_0, em streaming do SSD). Os
  selos (i) dizem os limites: o MLX conta a maior parte do carregamento em *Gerando*, o Diffusers só cita as partes do
  plano de memória. Também aparece o que precisou ser lido de novo enquanto a imagem era feita: em *Memória*, quanto o
  Mac leu dos discos e de volta do swap, e entre as etapas o tempo em que os passos esperaram blocos de um modelo em
  streaming do SSD. *Motor no máximo* é o pico do próprio motor para a imagem (como o macOS o conta para os processos dele) ao lado do que o plano de memória esperava (*previsto*); mais de 0,5 GB acima do plano é marcado. Antes de cada imagem os motores comparam o plano com a memória livre naquele momento: o MLX decodifica a imagem em blocos menores quando ela não caberia de uma vez (sem diferença visível), e uma imagem que ainda assim fica sem memória informa na tarefa quanto estava livre.
  Cada medição é um bloco próprio com tamanho e bits, tempo, memória e etapas lado a lado. **Parar**
  (ou Cancelar na barra de tarefas) para todas as imagens do benchmark; medições paradas saem da lista, pois não mediram
  nada por inteiro. **Copiar como tabela** coloca as medições na área de transferência como tabela
  Markdown com o chip e a memória dele. Cada medição indica a versão do app e o estado do código com que foi compilado
  (commit, + com mudanças não confirmadas, hora da compilação), assim medições de versões diferentes não se misturam. As
  imagens ficam no histórico.
  **Monitor** (menu do app VulKara → Monitor, ou o ícone do VulKara na barra de menus) abre uma janela pequena com o
  trabalho em andamento: modelo, tamanho, passos, progresso, segundos por passo, tempo restante e a memória do VulKara
  com seus motores (com a parte da GPU) comparada com o plano de memória do próprio trabalho, com o pico e o swap
  adicionado. No Mac em que as medições foram feitas (Mac mini M4, 16 GB) compara também o tempo por imagem e o pico
  com os números medidos do modelo (docs/MEASUREMENTS.md), só com os ajustes padrão. Verde fica abaixo, laranja mais de
  10 % acima, vermelho mais de 25 %; entre trabalhos nada é comparado. Abaixo: CPU e GPU deste Mac com os últimos
  minutos, memória, swap e o cache de streaming do SSD.

  ![Monitor](images/screenshots/pt-BR/monitor.jpg)

- **Registros**: o que os motores e instaladores informam, cada linha com data e hora. Downloads concluídos mostram
  tamanho e velocidade. **Copiar tudo** copia as linhas desta sessão como estão. Cada início do VulKara grava um arquivo
  de registro próprio (`~/Library/Application Support/VulKara/logs/session-2026-10-11_14-02-37.log`, com a data e a
  hora do início); os últimos 10 são mantidos, e os mais antigos são apagados no próximo início. O arquivo de uma sessão
  para em 5 MB com uma nota; a página continua mostrando todas as linhas. O `vulkara.log` único de versões anteriores é
  dividido em arquivos de sessão uma vez.
- **Novidades**: o que mudou de versão para versão, as mais recentes primeiro; a versão instalada fica marcada. Os
  ícones pequenos na parte de baixo da navegação são, em duas linhas, Ajustes, Registros, Novidades, Licenças e Sobre.

  ![Novidades](images/screenshots/pt-BR/changelog.jpg)

<table>
<tr>
<td><img src="images/screenshots/pt-BR/licenses.jpg" alt="Licenças"></td>
<td><img src="images/screenshots/pt-BR/about.jpg" alt="Sobre"></td>
</tr>
</table>

- **Licenças**: para cada modelo conhecido, a licença e se o modelo e suas imagens podem ser usados comercialmente
  (*Sim*, *Com condições*, *Não*), o software do app e dos runtimes, e a licença do VulKara.
  **Instalados** lista os modelos e LoRAs deste Mac. Os modelos da lista recebem a entrada correspondente. Para todos os
  outros, o app lê a licença de onde eles vieram: as permissões dos criadores no Civitai ou a licença no model card do
  Hugging Face. Um arquivo sem origem conhecida é procurado no Civitai pelo checksum, ou por uma pasta com o nome do
  repositório do Hugging Face (`owner_repo_SD1`). Se isso não encontrar nada, **Indicar a página** aceita um link do
  Civitai ou do Hugging Face. A licença do modelo base (por exemplo, CreativeML Open RAIL-M para o SD 1.5) é adicionada,
  e *Modelo* e *Imagens* mostram a mais restritiva das duas. O que foi lido fica guardado como `licence.json` na pasta
  do modelo: vai para a Lixeira com o modelo e volta com ele. **Verificar de novo** lê todas outra vez.
- **Sobre**: versão, este Mac pelo nome (por exemplo, *Mac mini (2024) · Apple M4 · 16 GB*) e o macOS, o que roda onde, as exigências de licença dos modelos e as medidas de conteúdo descritas
  abaixo.

### Relatar um problema

**Relatar um problema** na página Registros (também com link em *Licença e suporte* na página Sobre) prepara um registro
para uma issue no GitHub. Nada sai do Mac, a menos que você mesmo publique.

<table>
<tr>
<td width="50%"><img src="images/screenshots/pt-BR/report_sessions.jpg" alt="Escolhendo a sessão"></td>
<td width="50%"><img src="images/screenshots/pt-BR/report_log.jpg" alt="O registro, verificado quanto a dados pessoais"></td>
</tr>
</table>

1. **Escolha a sessão** em que o problema aconteceu. A lista mostra as últimas 10 com o dia, o horário do início até a
   última linha, o número de linhas, quantas linhas falam de um erro (*error*, *failed*, *Traceback*) e qual é a
   *Esta sessão*. A sessão anterior mais recente com erros vem escolhida de início.
2. **Leia o registro.** **Mostrar registro** o mostra com os dados pessoais substituídos por `****`, e um resumo do que
   foi ocultado (por exemplo, *Hidden: 41 paths, 2 tokens, 3 prompts and texts*). São ocultados: seu nome de usuário e
   sua pasta pessoal (mostrada como `~`), o nome do Mac, os nomes dos seus discos e das suas próprias pastas, nomes de
   arquivos de imagem e vídeo, prompts, prompts negativos, legendas, notas, títulos e descrições, tokens de acesso e
   chaves, as queries de links, endereços de e-mail, IP e MAC, e IDs. Nomes de modelos e LoRAs, as pastas do próprio app
   (`models`, `loras`, `runtimes`, …), checksums e mensagens de erro ficam, porque mostram o que deu errado. Leia mesmo
   assim antes de publicar: uma issue é pública.
3. **Copiar** coloca o registro na área de transferência com um cabeçalho curto (versão do VulKara, versão do macOS, o
   modelo do Mac com chip e memória). **Abrir issue no GitHub** copia o mesmo e abre uma nova issue do VulKara no
   navegador, com um título e um texto curto a preencher; cole o registro abaixo dele (⌘V). Uma issue do GitHub aceita
   cerca de 65.000 caracteres: para um registro mais longo, as linhas mais recentes são copiadas para a issue e o
   diálogo diz quantas linhas anteriores ficaram de fora. **Outra sessão** volta à lista, **Fechar** encerra.
