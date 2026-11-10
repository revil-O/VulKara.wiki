# Hardware, Registos, Novidades, Licenças, Acerca

![Hardware](images/screenshots/pt-PT/hardware.jpg)

- **Hardware**: este Mac tal como os motores o veem. O chip com os seus núcleos de desempenho e de eficiência, a
  memória unificada e a parte dela que o Metal deixa um processo utilizar (o orçamento da GPU, cerca de três quartos), os núcleos
  da GPU, um **monitor de recursos** (a memória que o VulKara e os seus motores ocupam, o que o sistema utiliza, a CPU e a GPU tal como o respetivo controlador as indica, o swap no SSD, a cada dois segundos),
  as caches do streaming do SSD com o espaço livre no respetivo disco e os **limites de segurança** de Definições → Motor:
  memória mantida livre, streaming do SSD, cache de passos, runtime preferido. **Copiar informações** coloca tudo isto na
  área de transferência, para um relatório de erro.
  **Benchmark** mede um modelo neste Mac: escolha o modelo, um tamanho (o dele, 512, 768 ou 1024 px) e de uma a três
  imagens, depois **Medir**. As imagens passam pela fila com os passos, a orientação e o sampler do modelo e o mesmo
  prompt e a mesma seed para todos os modelos; a primeira também carrega o modelo. **Prompt novo por imagem** acrescenta um número ao prompt de cada imagem, para
  que cada uma codifique o seu prompt como um prompt alterado; sem isto, as imagens depois da primeira tiram o prompt
  codificado da cache. A tabela mostra os segundos por
  passo, a imagem inteira (a primeira com o carregamento), a memória máxima do VulKara com os seus motores (como o macOS
  a conta, com o que a GPU ocupa) e do sistema e o swap que a
  imagem adicionou (destacado a partir de 0,5 GB: a memória ficou curta e cada passo fica mais lento), e numa coluna própria as
  etapas por que o motor passou (passagem para Diffusers, preparação do streaming do SSD, quantização, carregamento,
  geração), cada uma com o seu tempo; uma percentagem que sobe fica numa só linha. *Bits* mostra em que tamanho correu
  cada parte do modelo (transformer 8 bits, codificador de texto 4 bits, um tipo GGUF como Q8_0, em streaming do SSD).
  Os distintivos (i) indicam os limites: o MLX conta a maior parte do carregamento em *A gerar*, o Diffusers só indica
  as partes do plano de memória. Também aparece o que teve de ser lido de novo enquanto a imagem era feita: em
  *Memória*, quanto o Mac leu dos discos e de volta do swap, e entre as etapas o tempo em que os passos esperaram por
  blocos de um modelo em streaming do SSD. *Motor no máximo* é o pico do próprio motor para a imagem (tal como o macOS o conta para os processos do motor) ao lado do que o plano de memória esperava (*previsto*); mais de 0,5 GB acima do plano fica marcado. Antes de cada imagem os motores comparam o plano com a memória livre nesse momento: o MLX descodifica a imagem em mosaicos quando não caberia de uma só vez (sem diferença visível), e uma imagem a que ainda assim falta memória indica na tarefa quanta estava livre.
  Cada medição é um bloco próprio com tamanho e bits, tempo, memória e etapas
  lado a lado. **Parar** (ou Cancelar na barra de tarefas) para todas as imagens do benchmark; medições paradas saem da
  lista, pois não mediram nada por inteiro. **Copiar como tabela** coloca as medições na área de transferência como
  tabela Markdown com o chip e a respetiva memória. Cada medição indica a versão da app e o estado do código com que foi
  compilada (commit, + com alterações não confirmadas, hora da compilação), para que medições de versões diferentes não
  se misturem. As imagens ficam no histórico.
  **Monitor** (menu da app VulKara → Monitor, ou o ícone do VulKara na barra de menus) abre uma janela pequena com o
  trabalho em curso: modelo, tamanho, passos, progresso, segundos por passo, tempo restante e a memória do VulKara com
  os seus motores (com a parte da GPU) comparada com o plano de memória do próprio trabalho, com o pico e o swap
  adicionado. No Mac em que as medições foram feitas (Mac mini M4, 16 GB) compara também o tempo por imagem e o pico
  com os números medidos do modelo (docs/MEASUREMENTS.md), só com as definições padrão. Verde fica abaixo, laranja mais
  de 10 % acima, vermelho mais de 25 %; entre trabalhos nada é comparado. Abaixo: CPU e GPU deste Mac com os últimos
  minutos, memória, swap e a cache de streaming do SSD.

  ![Monitor](images/screenshots/pt-PT/monitor.jpg)

- **Registos**: o que os motores e instaladores comunicam, cada linha com data e hora. As transferências concluídas
  mostram tamanho e velocidade. **Copiar tudo** copia as linhas desta sessão tal como estão. Cada arranque do VulKara
  grava um ficheiro de registo próprio (`~/Library/Application Support/VulKara/logs/session-2026-10-11_14-02-37.log`,
  com a data e a hora do arranque); os últimos 10 são mantidos, e os mais antigos são apagados no arranque seguinte. O
  ficheiro de uma sessão para nos 5 MB com uma nota; a página continua a mostrar todas as linhas. O `vulkara.log` único
  de versões anteriores é dividido em ficheiros de sessão uma vez.
- **Novidades**: o que mudou de versão para versão, as mais recentes primeiro; a versão instalada fica assinalada. Os
  ícones pequenos na parte de baixo da navegação são, em duas linhas, Definições, Registos, Novidades, Licenças e Acerca.

  ![Novidades](images/screenshots/pt-PT/changelog.jpg)

<table>
<tr>
<td><img src="images/screenshots/pt-PT/licenses.jpg" alt="Licenças"></td>
<td><img src="images/screenshots/pt-PT/about.jpg" alt="Acerca"></td>
</tr>
</table>

- **Licenças**: para cada modelo conhecido, a licença e se o modelo e as suas imagens podem ser utilizados
  comercialmente (*Sim*, *Com condições*, *Não*), o software da app e dos runtimes, e a licença do VulKara.
  **Instalados** lista os modelos e LoRAs deste Mac. Os modelos da lista recebem a entrada correspondente. Para todos os
  outros, a app lê a licença na sua origem: as permissões dos criadores no Civitai ou a licença no model card do
  Hugging Face. Um ficheiro sem origem conhecida é procurado no Civitai pelo checksum, ou por uma pasta com o nome do
  repositório do Hugging Face (`owner_repo_SD1`). Se isso não encontrar nada, **Indicar a página** aceita uma ligação do
  Civitai ou do Hugging Face. A licença do modelo base (por exemplo, CreativeML Open RAIL-M para o SD 1.5) é acrescentada,
  e *Modelo* e *Imagens* mostram a mais restritiva das duas. O que foi lido fica guardado como `licence.json` na pasta
  do modelo: vai para o Lixo com o modelo e volta com ele. **Verificar de novo** volta a ler todas.
- **Acerca**: versão, este Mac pelo nome (por exemplo, *Mac mini (2024) · Apple M4 · 16 GB*) e o macOS, o que é executado onde, as exigências de licença dos modelos e as medidas de conteúdo descritas
  abaixo.

### Comunicar um problema

**Comunicar um problema** na página Registos (também com ligação em *Licença e suporte* na página Acerca) prepara um
registo para uma issue no GitHub. Nada sai do Mac, a menos que o publique.

<table>
<tr>
<td width="50%"><img src="images/screenshots/pt-PT/report_sessions.jpg" alt="A escolher a sessão"></td>
<td width="50%"><img src="images/screenshots/pt-PT/report_log.jpg" alt="O registo, verificado quanto a dados pessoais"></td>
</tr>
</table>

1. **Escolha a sessão** em que o problema aconteceu. A lista mostra as últimas 10 com o dia, a hora desde o arranque
   até à última linha, o número de linhas, quantas linhas falam de um erro (*error*, *failed*, *Traceback*) e qual é a
   *Esta sessão*. A sessão anterior mais recente com erros vem escolhida de início.
2. **Leia o registo.** **Mostrar registo** mostra-o com os dados pessoais substituídos por `****`, e um resumo do que
   foi ocultado (por exemplo, *Hidden: 41 paths, 2 tokens, 3 prompts and texts*). São ocultados: o seu nome de
   utilizador e a sua pasta pessoal (mostrada como `~`), o nome do Mac, os nomes dos seus discos e das suas próprias
   pastas, nomes de ficheiros de imagem e vídeo, prompts, prompts negativos, legendas, notas, títulos e descrições,
   tokens de acesso e chaves, as queries de ligações, endereços de e-mail, IP e MAC, e IDs. Os nomes de modelos e LoRAs,
   as pastas da própria app (`models`, `loras`, `runtimes`, …), os checksums e as mensagens de erro ficam, porque
   mostram o que correu mal. Leia-o mesmo assim antes de publicar: uma issue é pública.
3. **Copiar** coloca o registo na área de transferência com um cabeçalho curto (versão do VulKara, versão do macOS, o
   modelo do Mac com chip e memória). **Abrir issue no GitHub** copia o mesmo e abre uma nova issue do VulKara no
   navegador, com um título e um texto curto a preencher; cole o registo por baixo dele (⌘V). Uma issue do GitHub aceita
   cerca de 65 000 carateres: para um registo mais longo, as linhas mais recentes são copiadas para a issue e a caixa de
   diálogo indica quantas linhas anteriores ficaram de fora. **Outra sessão** volta à lista, **Fechar** termina.
