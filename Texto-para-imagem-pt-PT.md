# Texto para imagem

![Texto para imagem](images/screenshots/pt-PT/text.jpg)

Descreva a imagem no campo do prompt e prima **Gerar** (ou ⌘↩). Os resultados aparecem por baixo do prompt como
miniaturas. Uma tarefa em curso mostra o progresso na sua miniatura, e uma tarefa em espera mostra a sua posição na
fila. Clique numa miniatura para a abrir na [vista grande](A-vista-grande-pt-PT#18-a-vista-grande).

- O **×** no canto de uma miniatura retira-a da lista (a imagem continua no histórico); numa tarefa em curso,
  cancela-a. As tarefas canceladas e falhadas são removidas da mesma forma.
- Uma miniatura de tarefa mostra o essencial. O cursor sobre o seu **ⓘ** abre todos os detalhes: o prompt completo,
  tamanho, passos e seed, uma nota sobre como foi feita e o erro completo de uma tarefa que falhou.
- Um **ⓘ** numa imagem abre a respetiva nota da mesma forma, por exemplo quando foi feita com Diffusers em vez de MLX.
- **Rápido (8 passos)** (FLUX.1 [dev] e os seus fine-tunes, abaixo de Passos): a imagem em 8 passos em vez de 20–50,
  com o LoRA Turbo-Alpha da alimama e a guidance 3,5 da sua ficha; passos e guidance são definidos pela opção. Num Mac
  mini com 16 GB uma imagem de 1024 px demorou 4:18 em vez de 11:04 min (28 passos); a composição muda, a qualidade
  mantém-se. O LoRA é descarregado uma vez para os teus LoRAs com o botão ao lado da opção (694 MB, a licença não
  comercial do FLUX.1 [dev]).
- **Ampliador de prompt** (FLUX 3 Image Klein, Texto para imagem, ao lado de Gerar): o FLUX 3 foi treinado com
  descrições completas de cenas; o ampliador da Black Forest Labs (4 bits, MLX) escreve primeiro uma a partir do seu
  prompt – tema, ambiente, luz, câmara, cores. Um prompt que já é uma descrição completa segue como está, tal como o
  de uma edição com imagem. É transferido uma vez (5,7 GB) com o botão ao lado da opção ou na página Modelos (modelos
  auxiliares); ocupa a memória só para o prompt (cerca de 30 s) e depois é libertado, e a descrição que escreveu
  passa a ser a nota da imagem.

  ![Texto para imagem com FLUX 3: a opção Ampliador de prompt ao lado de Gerar](images/screenshots/pt-PT/generate_upsampler.jpg)

- **Melhorador de prompt** (ERNIE-Image, Texto para imagem, ao lado de Gerar): a mesma opção executa com o
  ERNIE-Image o melhorador da Baidu (Ministral 3 3B, 16 bits, 7,7 GB transferidos uma vez), que reescreve um prompt
  curto como uma descrição rica; desligado, o prompt vai como foi escrito. A descrição passa a ser a nota da imagem; num
  Mac de 16 GB o modelo de imagem é descarregado da memória enquanto o melhorador escreve. Escreve em inglês, seja qual for a língua do prompt; cerca de
  um minuto num M2.

- **Selo de IA da UE** (ao lado de Gerar): coloca, de forma visível, o ícone da Comissão Europeia para conteúdo de IA
  no canto inferior direito de cada imagem. *AI GENERATED* para imagens feitas a partir de um prompt (Texto, Ilusão),
  *AI MODIFIED* quando uma imagem sua é alterada (Imagem, Inpainting), ou o *AI* redondo. **Tom automático** utiliza o
  ícone preto num canto claro e o branco num canto escuro; *Escuro* e *Claro* fixam-no. Tamanhos pequeno, médio e
  grande; **Discreto** é o ícone com 50 % de transparência. Uma pré-visualização mostra o ícone escolhido. É colocado
  depois de o filtro de conteúdo aprovar a imagem; de qualquer forma, cada imagem leva a nota no próprio ficheiro. Não
  se aplica a vídeos.
- Uma imagem com selo guarda uma cópia sem o selo (na pasta oculta `.unlabelled` ao lado dela). Quando é utilizada
  como entrada de Imagem, Inpainting, Melhorar, Ampliar ou Restaurar, é essa cópia que é utilizada, pelo que a nova
  imagem recebe um só selo, sem o antigo a aparecer por baixo. Mover um item do histórico com os seus ficheiros para o
  Lixo move também a cópia.

  ![O botão do selo](images/screenshots/pt-PT/ai_label.jpg)

  ![Os detalhes de uma tarefa, abertos com o cursor sobre o seu ⓘ](images/screenshots/pt-PT/job_details.jpg)

| Definição | Intervalo | O que faz |
| --- | --- | --- |
| **Modelo** | modelos de imagem instalados | O modelo define a maior parte do aspeto. Consulte [Mudar de modelo](#mudar-de-modelo) para saber o que muda com ele. |
| **Estilo** | 20 estilos em 4 grupos | Envolve o prompt num modelo de estilo, consulte [Estilos](Estilos-pt-PT#4-estilos). |
| **Tamanho** | 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 | Cada miniatura mostra as suas proporções. O tamanho é escolhido de modo a corresponder ao número de píxeis para o qual o modelo foi treinado. A largura e a altura também podem ser escolhidas diretamente. |
| **Passos** | 1–80 | Mais passos dão mais detalhe, até certo ponto. 20–30 serve para a maioria dos modelos; os modelos turbo precisam de 4–8, e mais passos só demoram mais. |
| **Guidance** | 0–20, em passos de 0,1 | Quanto a imagem segue o prompt. A régua por cima do nivelador marca 0, 5, 10, 15 e 20. O SDXL funciona melhor com 5–7, o SD 1.5 com 7–9, o FLUX com 3–4. |
| **Controlo** | Nenhum, Pose, Profundidade, Contornos, Line art, Rabisco, Tile | Orienta a composição com uma imagem de controlo, consulte abaixo. Só aparece quando o modelo o suporta. |
| **Sampler** | depende da família | O método que remove o ruído passo a passo. *Predefinido* é o do próprio modelo. A segunda lista define o escalonamento do ruído (Karras, Exponential, Beta); fica desativada enquanto o sampler é *Predefinido*. |
| **Seed** | número ou vazio | A mesma seed com as mesmas definições dá a mesma imagem. Vazio significa aleatório; o botão do dado volta a aleatório. |
| **Seeds** (várias imagens) | Em sequência ou Cada uma aleatória | Em sequência: as imagens usam a seed, depois seed + 1, + 2 … Cada uma aleatória: cada imagem recebe a sua própria seed aleatória. O histórico guarda a seed de cada imagem, por isso «Gerar de novo» repete exatamente essa imagem. |
| **Imagens** | 1–20 | Quantas imagens são feitas, cada uma com a sua própria seed. |
| **LoRAs** | até 3 | Complementos que ensinam ao modelo um estilo, uma pessoa ou um objeto, cada um com o seu próprio peso (−2 a 2; os botões − e + ao lado mudam em décimas, também no telemóvel). Só são oferecidas LoRAs da família do modelo. |
| **Fora da imagem** | texto | O prompt negativo: o que não deve aparecer. Só aparece quando o modelo o suporta. |

### Refinar rostos (SD 1.5, SDXL)

O SD 1.5 e o SDXL pintam muitas vezes rostos pequenos desfocados ou distorcidos (imagens de corpo inteiro, grupos,
ruas). Com **Refinar rostos**, depois da imagem cada um dos quatro maiores rostos é pintado de novo: a zona à volta em
tamanho total, com o mesmo modelo, prompt e semente a uma **Intensidade** de 40 % (20–60 %), e reposto com uma margem
suave. Um rosto que já ocupa grande parte da imagem (um retrato) fica como está; a nota do trabalho indica quantos
rostos foram refinados. O detetor de rostos (YuNet, MIT, 0,2 MB) é transferido uma vez; não é preciso outro modelo e a
memória fica como para a própria imagem.

Num Mac mini de 16 GB cada rosto demorou cerca de 10–25 s com SD 1.5 e 40–70 s com SDXL (MEASUREMENTS 7cf). Numa
multidão, um rosto minúsculo é pintado juntamente com a cabeça, pelo que um transeunte desfocado pode passar a ser
outra pessoa. Só para modelos SD 1.5 e SDXL no motor Diffusers, em Texto para imagem e Imagem para imagem.

![Refinar rostos](images/screenshots/pt-PT/generate_face_detail.jpg)

### Mudar de modelo

O primeiro modelo de uma página traz os seus próprios passos, guidance e tamanho. A partir daí, escolher outro modelo
mantém as definições, para que os modelos possam ser comparados com os mesmos valores:

- **Passos, guidance, seed e tamanho** ficam como estão. Quando diferem do que o novo modelo sugere, surge um **!**
  laranja por cima dos niveladores, ao lado de **Valores do modelo**: o cursor sobre ele mostra a sugestão (*Este
  modelo sugere 4 passos e guidance 0, 1024×1024*), e o botão aplica-a.
- **De onde vem a sugestão**: se o cartão do modelo os nomear, os passos, a guidance, o sampler, o percurso de sigmas
  e o prompt negativo de quem o fez são lidos na importação e passam a ser os valores próprios do modelo; o aviso
  nomeia então também o sampler (*Quem o fez recomenda o sampler DPM++ SDE Karras.*), e **Valores do modelo**
  aplica-o com o resto. Um modelo cujo cartão nada diga mantém os valores que o VulKara tem para a sua família.
- **Valores para os quais o modelo não foi feito** recebem um **!** laranja ao lado de *Passos* ou *Guidance*, com um
  botão que aplica o valor próprio do modelo: passos acima do dobro do que um modelo destilado espera (*Feito para 4
  passos: mais passos demoram mais sem dar uma imagem melhor.*), guidance num modelo que não tem guidance (FLUX.1
  [schnell], um FLUX.2 [klein] destilado) e guidance acima de 1 num modelo feito sem ela (SDXL Turbo, Z-Image-Turbo,
  Chroma1-Flash), em que cada passo é executado duas vezes. Na Tela, o **!** aparece ao lado de *Passos*.
- Só muda um **tamanho** que o novo modelo não consegue calcular, para o mais próximo que consegue nas mesmas
  proporções (o SD 1.5 vai até 768 px). Ao voltar a um modelo que consegue, o tamanho escolhido antes regressa, a menos
  que o tenha alterado entretanto.
- **Sampler**: o sampler escolhido continua escolhido. Um modelo que não o tem é executado com o sampler predefinido; um
  **!** laranja ao lado de *Sampler* avisa disso quando o cursor está sobre ele. Voltar ao modelo anterior repõe-no.
- **Só os samplers do criador**: quando o cartão do modelo indica os samplers com que o criador o usa, a lista mostra
  só esses, com *Predefinido* (o recomendado) primeiro; um (i) ao lado de *Sampler* avisa disso. Um cartão que não
  indica nenhum mantém a lista completa.
- O que o novo modelo não aceita é retirado: LoRAs de outra família e um tipo de controlo que ele não tem. O prompt
  negativo próprio de um modelo só é preenchido quando o campo está vazio.
- Um modelo que a app reconheceu, mas ainda não consegue executar, avisa disso na página antes de qualquer coisa ser
  enviada.

### Imagens de controlo (ControlNet)

**Controlo** mantém a composição de uma imagem de controlo:

![Uma pose desenhada no Editor de pose (esquerda) e a imagem SDXL feita com ela (direita)](images/controlnet_example.jpg)


| Tipo | Imagem de controlo | SD 1.5 | SDXL | SD 3.5 M | SD 3.5 L | FLUX.1 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| Pose | um esqueleto do [Editor de pose](Editor-de-pose-pt-PT#11-editor-de-pose) ou uma foto cuja pose é detetada | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Profundidade | um mapa de profundidade ou uma foto cuja profundidade é estimada | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Contornos (Canny) | contornos brancos sobre preto ou uma foto cujos contornos são traçados | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Line art | um desenho de linhas ou uma foto transformada num | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Rabisco | um esboço rápido ou uma foto reduzida a um | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> |
| Tile | uma imagem cujo conteúdo é mantido enquanto os detalhes são repintados | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | | <img src="images/icons/check.svg" width="14" height="14" alt="sim"> | |

- Deixe **É uma foto: prepará-la primeiro** ativado quando a imagem de controlo for uma foto normal. Desative-o quando a
  imagem de controlo já for um esqueleto, um mapa de profundidade ou uma imagem de contornos.
- **Modelo de profundidade** (com Profundidade e uma foto): *Small* (rápido, predefinição) ou *Base* (contornos mais finos: cabelo, plantas, postes finos; 0,2 s, transferido uma vez, 390 MB, licença não comercial).
- **Peso** (0–2) define com que rigor o resultado segue a imagem de controlo.
- O modelo de controlo é transferido na primeira vez que é utilizado.

### Texto e composições (MOSS-Image)

O MOSS-Image escreve texto na imagem (inglês e chinês): entre aspas, com quebras de linha onde pertencem. Uma composição
fixa onde fica cada coisa: o prompt é então o JSON que o nó *MOSS-Image Layout Prompt* do ComfyUI escreve, com uma
descrição da imagem inteira e uma entrada por caixa. Uma caixa é `[cima, esquerda, baixo, direita]` em píxeis a partir do
centro da imagem (um cartaz de 768 px vai de −384 a 384); uma entrada é `text` (com o texto a escrever), `object` ou
`character`:

```json
{"summary":{"caption":"A poster for a bakery, warm morning light, clean typography"},
 "items":[{"label":"text","caption":"headline in bold serif letters","text":"FRESH BREAD","bbox":[-340,-300,-220,300]},
          {"label":"object","caption":"a round loaf of sourdough bread on a wooden board","bbox":[-150,-250,250,250]},
          {"label":"text","caption":"small caption line","text":"baked every morning","bbox":[300,-200,360,200]}],
 "bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

Cole como prompt: a imagem segue as caixas. Imagem para imagem e LoRAs funcionam como nos outros modelos (o ComfyUI
mapeia as camadas de uma LoRA nos ficheiros fundidos do modelo).

### Design e texto (Ming-Image)

O Ming-Image 0.2 Design (inclusionAI, MIT) foi feito para design: cartazes, imagens de produto, esboços de interface e
texto em imagens. Ponha cada palavra que deve aparecer entre aspas e diga o que é (título, subtítulo, botão) e como
fica. Corre com o ComfyUI e as definições do fabricante, 12 passos e guidance 1 (portanto sem prompt negativo), a
1024 px em Macs com 16 ou 24 GB e a 2048 px a partir de 32 GB. Num Mac mini M4 com 16 GB uma imagem a 1024 px demora
cerca de 7 minutos (cerca de 21,5 s por passo); aí o codificador de texto (12,8 GB) pode usar o swap enquanto lê um
prompt novo, o que o cartão mostra com um **!** laranja e o trabalho regista. O mesmo prompt outra vez é mais rápido.
Imagem para imagem funciona: com força 0,5 mantém a composição da fotografia e muda a luz e a estação do ano, com 0,8
pinta uma cena nova com a mesma composição. Não são oferecidas LoRAs para o Ming-Image: as suas LoRAs não se distinguem
das do Z-Image.

Uma parte de imagem que importe (um ficheiro GGUF, o ficheiro bf16 ou int8 da Comfy-Org) é reconhecida como Ming-Image
e recebe o codificador de texto e o VAE do repositório da Comfy-Org. Ficheiros do Ming que um VulKara anterior tomou por
Z-Image são reclassificados como Ming-Image no arranque seguinte: o codificador de texto e o VAE são transferidos antes
da primeira imagem, e as partes do Z-Image de que o modelo já não precisa vão para o Lixo.
