# Texto para imagem

![Texto para imagem](images/screenshots/pt-BR/text.jpg)

Descreva a imagem no campo de prompt e pressione **Gerar** (ou ⌘↩). Os resultados aparecem abaixo do prompt como
miniaturas. Uma tarefa em andamento mostra o progresso na sua miniatura, e uma tarefa em espera mostra sua posição na
fila. Clique numa miniatura para abri-la na [visualização grande](A-visualizacao-grande-pt-BR#18-a-visualização-grande).

- O **×** no canto de uma miniatura a tira da lista (a imagem continua no histórico); numa tarefa em andamento, ele a
  cancela. Tarefas canceladas e com falha são removidas da mesma forma.
- Uma miniatura de tarefa mostra o essencial. O ponteiro sobre o seu **ⓘ** abre todos os detalhes: o prompt completo,
  tamanho, passos e seed, uma nota sobre como foi feita e o erro completo de uma tarefa que falhou.
- Um **ⓘ** numa imagem abre a nota dela da mesma forma, por exemplo quando foi feita com Diffusers em vez de MLX.
- **Rápido (8 passos)** (FLUX.1 [dev] e seus fine-tunes, abaixo de Passos): a imagem em 8 passos em vez de 20–50, com
  o LoRA Turbo-Alpha da alimama e a guidance 3,5 da sua ficha; passos e guidance são definidos pela opção. Em um Mac
  mini com 16 GB uma imagem de 1024 px levou 4:18 em vez de 11:04 min (28 passos); a composição muda, a qualidade se
  mantém. O LoRA é baixado uma vez nos seus LoRAs com o botão ao lado da opção (694 MB, a licença não comercial do
  FLUX.1 [dev]).
- **Ampliador de prompt** (FLUX 3 Image Klein, Texto para imagem, ao lado de Gerar): o FLUX 3 foi treinado com
  descrições completas de cenas; o ampliador da Black Forest Labs (4 bits, MLX) escreve primeiro uma a partir do seu
  prompt – tema, ambiente, luz, câmera, cores. Um prompt que já é uma descrição completa vai como está, assim como o
  de uma edição com imagem. Ele é baixado uma vez (5,7 GB) com o botão ao lado da opção ou na página Modelos (modelos
  auxiliares); ocupa a memória só para o prompt (cerca de 30 s) e depois é liberado, e a descrição que ele escreveu
  vira a nota da imagem.

  ![Texto para imagem com FLUX 3: a opção Ampliador de prompt ao lado de Gerar](images/screenshots/pt-BR/generate_upsampler.jpg)

- **Aprimorador de prompt** (ERNIE-Image, Texto para imagem, ao lado de Gerar): a mesma opção executa com o
  ERNIE-Image o aprimorador da Baidu (Ministral 3 3B, 16 bits, 7,7 GB baixados uma vez), que reescreve um prompt curto
  como uma descrição rica; desligado, o prompt vai como foi escrito. A descrição vira a nota da imagem; num Mac de 16 GB
  o modelo de imagem é descarregado da memória enquanto o aprimorador escreve. Ele escreve em inglês, seja qual for o idioma do prompt; cerca
  de um minuto num M2.

- **Selo de IA da UE** (ao lado de Gerar): coloca, de forma visível, o ícone da Comissão Europeia para conteúdo de IA no
  canto inferior direito de cada imagem. *AI GENERATED* para imagens feitas a partir de um prompt (Texto, Ilusão),
  *AI MODIFIED* quando uma imagem sua é alterada (Imagem, Inpainting), ou o *AI* redondo. **Tom automático** usa o
  ícone preto num canto claro e o branco num canto escuro; *Escuro* e *Claro* o fixam. Tamanhos pequeno, médio e
  grande; **Discreto** é o ícone com 50 % de transparência. Uma prévia mostra o ícone escolhido. Ele é colocado depois
  que o filtro de conteúdo aprova a imagem; de qualquer forma, toda imagem leva a nota no próprio arquivo. Não vale
  para vídeos.
- Uma imagem com selo guarda uma cópia sem o selo (na pasta oculta `.unlabelled` ao lado dela). Quando usada como
  entrada de Imagem, Inpainting, Melhorar, Ampliar ou Restaurar, é essa cópia que é usada, então a nova imagem recebe
  um só selo, sem o antigo aparecendo por baixo. Mover um item do histórico com seus arquivos para a Lixeira move a
  cópia também.

  ![O botão do selo](images/screenshots/pt-BR/ai_label.jpg)

  ![Os detalhes de uma tarefa, abertos pelo ponteiro sobre o seu ⓘ](images/screenshots/pt-BR/job_details.jpg)

| Ajuste | Faixa | O que faz |
| --- | --- | --- |
| **Modelo** | modelos de imagem instalados | O modelo define a maior parte do visual. Veja [Trocar de modelo](#trocar-de-modelo) para saber o que muda com ele. |
| **Estilo** | 20 estilos em 4 grupos | Envolve o prompt num modelo de estilo, veja [Estilos](Estilos-pt-BR#4-estilos). |
| **Tamanho** | 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 | Cada miniatura mostra suas proporções. O tamanho é escolhido para corresponder ao número de pixels para o qual o modelo foi treinado. Largura e altura também podem ser escolhidas diretamente. |
| **Passos** | 1–80 | Mais passos dão mais detalhes, até certo ponto. 20–30 serve para a maioria dos modelos; modelos turbo precisam de 4–8, e mais passos só demoram mais. |
| **Guidance** | 0–20, em passos de 0,1 | O quanto a imagem segue o prompt. A régua acima do controle deslizante marca 0, 5, 10, 15 e 20. SDXL funciona melhor com 5–7, SD 1.5 com 7–9, FLUX com 3–4. |
| **Controle** | Nenhum, Pose, Profundidade, Bordas, Line art, Rabisco, Tile | Guia a composição com uma imagem de controle, veja abaixo. Só aparece quando o modelo tem suporte. |
| **Sampler** | depende da família | O método que remove o ruído passo a passo. *Padrão* é o do próprio modelo. A segunda lista define o agendamento de ruído (Karras, Exponential, Beta); ela fica desativada enquanto o sampler é *Padrão*. |
| **Seed** | número ou vazio | A mesma seed com os mesmos ajustes dá a mesma imagem. Vazio significa aleatório; o botão do dado volta para aleatório. |
| **Seeds** (várias imagens) | Em sequência ou Cada uma aleatória | Em sequência: as imagens usam a seed, depois seed + 1, + 2 … Cada uma aleatória: cada imagem recebe sua própria seed aleatória. O histórico guarda a seed de cada imagem, então “Gerar de novo” repete exatamente essa imagem. |
| **Imagens** | 1–20 | Quantas imagens são feitas, cada uma com sua própria seed. |
| **LoRAs** | até 3 | Complementos que ensinam ao modelo um estilo, uma pessoa ou um objeto, cada um com seu próprio peso (−2 a 2; os botões − e + ao lado mudam em décimos, também no celular). Só são oferecidas LoRAs da família do modelo. |
| **Fora da imagem** | texto | O prompt negativo: o que não deve aparecer. Só aparece quando o modelo tem suporte. |

### Refinar rostos (SD 1.5, SDXL)

SD 1.5 e SDXL costumam pintar rostos pequenos borrados ou distorcidos (imagens de corpo inteiro, grupos, ruas). Com
**Refinar rostos**, depois da imagem cada um dos quatro maiores rostos é pintado de novo: a área ao redor em tamanho
total, com o mesmo modelo, prompt e seed a uma **Intensidade** de 40 % (20–60 %), e devolvido com borda suave. Um
rosto que já ocupa grande parte da imagem (um retrato) fica como está; a nota do trabalho diz quantos rostos foram
refinados. O detector de rostos (YuNet, MIT, 0,2 MB) é baixado uma vez; nenhum outro modelo é necessário e a memória
fica como para a própria imagem.

Num Mac mini de 16 GB cada rosto levou cerca de 10–25 s com SD 1.5 e 40–70 s com SDXL (MEASUREMENTS 7cf). Numa
multidão, um rosto minúsculo é pintado junto com a cabeça, então um pedestre borrado pode virar outra pessoa. Só para
modelos SD 1.5 e SDXL no motor Diffusers, em Texto para imagem e Imagem para imagem.

![Refinar rostos](images/screenshots/pt-BR/generate_face_detail.jpg)

### Trocar de modelo

O primeiro modelo de uma página traz seus próprios passos, guidance e tamanho. Depois disso, escolher outro modelo
mantém os ajustes, para que os modelos possam ser comparados com os mesmos valores:

- **Passos, guidance, seed e tamanho** ficam como estão. Quando diferem do que o novo modelo sugere, um **!** laranja
  aparece acima dos controles deslizantes ao lado de **Padrões do modelo**: o ponteiro sobre ele mostra a sugestão
  (*Este modelo sugere 4 passos e guidance 0, 1024×1024*), e o botão a aplica.
- **De onde vem a sugestão**: se o cartão do modelo os nomeia, os passos, a guidance, o sampler, o percurso de sigmas
  e o prompt negativo de quem o fez são lidos na importação e passam a ser os valores próprios do modelo; o aviso
  nomeia então também o sampler (*Quem o fez recomenda o sampler DPM++ SDE Karras.*), e **Padrões do modelo** o aplica
  junto com o resto. Um modelo cujo cartão nada diz mantém os valores que o VulKara tem para a sua família.
- **Valores para os quais o modelo não foi feito** recebem um **!** laranja ao lado de *Passos* ou *Guidance*, com um
  botão que aplica o valor próprio do modelo: passos acima do dobro do que um modelo destilado espera (*Feito para 4
  passos: mais passos demoram mais sem dar uma imagem melhor.*), guidance num modelo que não tem guidance (FLUX.1
  [schnell], um FLUX.2 [klein] destilado) e guidance acima de 1 num modelo feito sem ela (SDXL Turbo, Z-Image-Turbo,
  Chroma1-Flash), em que cada passo roda duas vezes. Na Tela, o **!** aparece ao lado de *Passos*.
- Só muda um **tamanho** que o novo modelo não consegue calcular, para o mais próximo que ele consegue nas mesmas
  proporções (SD 1.5 vai até 768 px). De volta a um modelo que consegue, o tamanho escolhido antes retorna, a menos que
  você o tenha mudado nesse meio-tempo.
- **Sampler**: o sampler escolhido continua escolhido. Um modelo que não o tem roda com o seu padrão; um **!** laranja
  ao lado de *Sampler* avisa isso quando o ponteiro está sobre ele. Voltar ao modelo anterior o traz de volta.
- **Só os samplers do criador**: quando o cartão do modelo nomeia os samplers com que o criador o usa, a lista mostra
  só esses, com *Padrão* (o recomendado) primeiro; um (i) ao lado de *Sampler* avisa isso. Um cartão que não nomeia
  nenhum mantém a lista completa.
- O que o novo modelo não aceita é retirado: LoRAs de outra família e um tipo de controle que ele não tem. O prompt
  negativo próprio de um modelo só é preenchido quando o campo está vazio.
- Um modelo que o app reconheceu, mas ainda não consegue executar, avisa isso na página antes que qualquer coisa seja
  enviada.

### Imagens de controle (ControlNet)

**Controle** mantém a composição de uma imagem de controle:

![Uma pose desenhada no Editor de pose (esquerda) e a imagem SDXL feita com ela (direita)](images/controlnet_example.jpg)


| Tipo | Imagem de controle | SD 1.5 | SDXL | SD 3.5 M | SD 3.5 L | FLUX.1 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| Pose | um esqueleto do [Editor de pose](Editor-de-pose-pt-BR#11-editor-de-pose) ou uma foto cuja pose é detectada | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Profundidade | um mapa de profundidade ou uma foto cuja profundidade é estimada | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Bordas (Canny) | bordas brancas sobre preto ou uma foto cujas bordas são traçadas | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Line art | um desenho de linhas ou uma foto transformada em um | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Rabisco | um esboço rápido ou uma foto reduzida a um | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Tile | uma imagem cujo conteúdo é mantido enquanto os detalhes são repintados | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | |

- Deixe **É uma foto: prepará-la antes** ativado quando a imagem de controle for uma foto normal. Desative quando a
  imagem de controle já for um esqueleto, um mapa de profundidade ou uma imagem de bordas.
- **Modelo de profundidade** (com Profundidade e uma foto): *Small* (rápido, padrão) ou *Base* (bordas mais finas: cabelo, plantas, postes finos; 0,2 s, baixado uma vez, 390 MB, licença não comercial).
- **Peso** (0–2) define o quanto o resultado segue rigorosamente a imagem de controle.
- O modelo de controle é baixado na primeira vez que é usado.

### Texto e layouts (MOSS-Image)

O MOSS-Image escreve texto na imagem (inglês e chinês): entre aspas, com quebras de linha onde couberem. Um layout fixa
onde cada coisa fica: o prompt é então o JSON que o nó *MOSS-Image Layout Prompt* do ComfyUI escreve, com uma descrição
da imagem inteira e uma entrada por caixa. Uma caixa é `[cima, esquerda, baixo, direita]` em pixels a partir do centro da
imagem (um pôster de 768 px vai de −384 a 384); uma entrada é `text` (com o texto a escrever), `object` ou `character`:

```json
{"summary":{"caption":"A poster for a bakery, warm morning light, clean typography"},
 "items":[{"label":"text","caption":"headline in bold serif letters","text":"FRESH BREAD","bbox":[-340,-300,-220,300]},
          {"label":"object","caption":"a round loaf of sourdough bread on a wooden board","bbox":[-150,-250,250,250]},
          {"label":"text","caption":"small caption line","text":"baked every morning","bbox":[300,-200,360,200]}],
 "bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

Cole como prompt: a imagem segue as caixas. Imagem para imagem e LoRAs funcionam como nos outros modelos (o ComfyUI
mapeia as camadas de uma LoRA nos arquivos fundidos do modelo).

### Design e texto (Ming-Image)

O Ming-Image 0.2 Design (inclusionAI, MIT) é feito para design: pôsteres, imagens de produto, rascunhos de interface e
texto em imagens. Coloque cada palavra que deve aparecer entre aspas e diga o que ela é (título, subtítulo, botão) e
como ela fica. Ele roda com o ComfyUI e os ajustes do fabricante, 12 passos e guidance 1 (portanto sem prompt negativo),
em 1024 px em Macs com 16 ou 24 GB e em 2048 px a partir de 32 GB. Num Mac mini M4 com 16 GB uma imagem a 1024 px leva
cerca de 7 minutos (cerca de 21,5 s por passo); lá o codificador de texto (12,8 GB) pode usar o swap enquanto lê um
prompt novo, o que o cartão mostra com um **!** laranja e o trabalho anota. O mesmo prompt de novo é mais rápido.
Imagem para imagem funciona: com força 0,5 ele mantém o layout da foto e muda a luz e a estação, com 0,8 pinta uma cena
nova no mesmo layout. LoRAs não são oferecidas para o Ming-Image: as LoRAs dele não se distinguem das do Z-Image.

Uma parte de imagem que você mesmo importa (um arquivo GGUF, o arquivo bf16 ou int8 da Comfy-Org) é reconhecida como
Ming-Image e recebe o codificador de texto e o VAE do repositório da Comfy-Org. Arquivos do Ming que um VulKara anterior
tomou por Z-Image são reclassificados como Ming-Image no próximo início: o codificador de texto e o VAE são baixados
antes da primeira imagem, e as partes do Z-Image de que o modelo não precisa mais vão para a Lixeira.
