# Modelos

**Recomendados** começa pelo Mac em que está a ser executado (por exemplo *MacBook Pro (13-inch, M2, 2022) · 24 GB*);
um modelo que só cabe com streaming do SSD mostra *streaming do SSD* com um **!**.

A página Modelos tem cinco separadores: **Instalados**, **Recomendados**, **Adicionar**, **Radar** e **Atualizações**. As transferências e
importações são executadas uma após a outra e aparecem no topo da página com o progresso. Modelos e LoRAs só são
instalados enquanto o disco dos modelos tiver pelo menos 50 GB livres; com menos, a importação é recusada e indica
quanto está livre (os pesquisadores marcam esses cartões e não os instalam). Uma transferência que não recebe dados
durante 3 minutos é interrompida e tentada mais uma vez; se voltar a encravar, a importação termina com um aviso para
verificar a ligação à internet (os ficheiros já completos são mantidos). Uma transferência lenta continua enquanto
chegarem dados.

### Instalados

![Modelos instalados](images/screenshots/pt-PT/models.jpg)

#### Modelos auxiliares

![Modelos auxiliares](images/screenshots/pt-PT/models_helpers.jpg)

**Auxiliares** (ou *Todos*, por baixo dos modelos e LoRAs) mostra os modelos pequenos que as ferramentas da app
utilizam, numa cor própria, cada um com uma imagem do que faz: o **filtro de conteúdo** (nudez e estimativa de idade),
**Restaurar** (o LaMa preenche danos, o DDColor coloriza), **deteção de pose e profundidade** (DWPose, Depth Anything),
os **ControlNets** de cada família de modelos, o **Real-ESRGAN** para Ampliar e as **ferramentas de foto** de Melhorar.
A contagem indica quantos deles estão neste Mac.

- Cada um é transferido de qualquer forma quando for necessário pela primeira vez; **Transferir** obtém-no antes (útil
  antes de ficar sem ligação).
- **Mover para o Lixo** liberta o respetivo espaço; volta da próxima vez que for necessário. O filtro de conteúdo é
  *Obrigatório*: verifica cada resultado e não pode ser removido.
- Cada auxiliar é transferido numa versão fixa e verificada (commit e SHA-256), nunca numa mais recente sem
  verificação; um que já tivesse sido transferido antes é verificado uma vez.

**Instalados** lista tudo o que está neste Mac, agrupado por tipo: **Modelos de imagem**, **Modelos de vídeo** e
**LoRAs**, cada grupo com a sua cor e a sua contagem. *Todos / Modelos / LoRAs* e a pesquisa restringem a lista. O
cartão de um modelo mostra a arquitetura e a memória de que precisa, *precisa de cerca de … GB de RAM (calculado)*: o (i)
ao lado explica que é calculada a partir do modelo com a sua compressão, mais uma reserva para o macOS e outras
aplicações; o de uma LoRA, a família (e a sub-base) a que se
destina e as palavras-gatilho; e uma etiqueta *ComfyUI* ou *Vídeo* quando se aplica. Os botões de um cartão:

- <img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> (só modelos): LoRAs para este modelo no Civitai ou no Hugging Face, consulte [LoRAs para um modelo](#loras-para-um-modelo).
- a seta abre a página de origem no Hugging Face ou no Civitai;
- o lápis dá-lhe um nome próprio na app, consulte [Nomes na app](#nomes-na-app);
- **Mostrar no Finder** mostra a respetiva pasta, e **Mover para o Lixo** remove-o (pode ser recuperado do Lixo).
  Um modelo adicionado como pasta no local é apenas desligado; os ficheiros ficam onde estão.

### Modelos copiados de outro Mac

Uma importação decide em função do Mac em que é executada: o plano de memória, se um ficheiro FP8 é armazenado como
GGUF de 8 bits, as cópias comprimidas guardadas para mais tarde. Uma pasta de modelo copiada de outro Mac (por exemplo,
importada num Mac com 24 GB e copiada para um com 16 GB) não foi importada aqui, pelo que não é executada aqui: o
respetivo cartão diz *Importado noutro Mac* com um **!** que indica qual Mac (pela memória), e uma tarefa, uma
incorporação ou um treino com ele é recusado com o mesmo conselho. Dois botões no cartão:

- **Importar de novo** move a cópia para o Lixo e volta a importar o modelo neste Mac a partir da sua origem, com o
  mesmo nome: o ficheiro neste Mac (se ainda estiver no mesmo sítio), o repositório do Hugging Face ou a página do
  Civitai. É verificado primeiro; um modelo que não pode ser importado aqui (demasiado grande para este Mac) fica como
  está.
- **Remover** move-o para o Lixo.

Sem o ficheiro original (um ficheiro que não está neste Mac, um modelo incorporado), só existe **Remover**: remova-o e
importe o modelo a partir do ficheiro em **Adicionar**. Cada importação regista em `model.json` o Mac em que foi feita
(`imported_on`: um ID derivado do Mac, não o número de série nem o UUID, e a respetiva memória); as importações mais
antigas são identificadas pela memória para a qual o plano foi feito.

**Modelos incompletos.** Um modelo cuja pasta não tem ficheiros de pesos (uma importação cancelada ou ficheiros apagados) leva no cartão *Incompleto – importar de novo ou remover* com um **!** que dá o motivo; uma tarefa, um embutir ou um treino com ele é recusado com uma frase clara em vez de um erro do motor. **Importar de novo** e **Remover** funcionam como descrito acima; sem origem conhecida só há **Remover**. Um modelo cujos ficheiros estão num disco não ligado não é marcado.

**Memória no limite.** O Qwen-Image 2.1 (Diffusers) num Mac de 16 GB leva a etiqueta *Memória no limite*: o plano de memória inclui o pico ao ler um prompt novo (medido cerca de 12,3 GB, [Medições](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md) 7do), um pouco mais do que o plano deixa livre. O **!** explica, incluindo a conversão única para 8 bits no primeiro arranque, que usa o swap. Com 24 GB a etiqueta é calculada, não medida. Os modelos importados antes recebem-na pela verificação única da biblioteca no primeiro arranque desta versão.

### Famílias de modelos

| Família | Runtime | Observações | Modelo / imagens para uso comercial |
| --- | --- | --- | --- |
| Stable Diffusion 1.5, 2.x | Diffusers | também checkpoints de inpainting | sim / sim (Open RAIL, restrições de utilização) |
| SDXL, incl. Turbo, Pony, Illustrious, NoobAI | Diffusers | as LoRAs de Pony, Illustrious e NoobAI são distinguidas das de SDXL comum; também checkpoints de inpainting (9 canais); um ficheiro de checkpoint passa uma vez a pasta do Diffusers (na importação; um importado antes, ao ser carregado pela primeira vez), que ao carregar precisa de menos swap com 16 GB | sim / sim (Open RAIL++) |
| Stable Diffusion 3.5 Medium / Large | Diffusers | | com condições (receitas abaixo de USD 1 milhão) |
| FLUX.1 [schnell] / [dev] | Diffusers ou MLX | também ficheiros GGUF | schnell sim / sim; dev não / sim |
| Chroma (Chroma1-HD, -Base, -Flash, fine-tunes) | Diffusers | guidance real com prompt negativo (duas passagens por passo, por isso mais lento do que o FLUX.1; o Chroma1-Flash precisa de 12 passos e nenhuma guidance – cerca de 7 minutos por imagem a 1024 px num M2 com 24 GB, em vez de cerca de 52); calculado em float16 no M1/M2, cerca de 40 % mais rápido do que bfloat16; safetensors e GGUF; os ficheiros únicos utilizam o T5 e o VAE do FLUX.1 | sim / sim (Apache 2.0) |
| FLUX.2 [klein] 4B / 9B, FLUX.2 [dev] | Diffusers; [klein] também MLX; [klein] 4B também como pacote MLX pronto em 4 bits (texto para imagem) | imagem para imagem utiliza a imagem como referência; LoRAs separadas por tamanho | 4B sim / sim; 9B e [dev] não / sim |
| Qwen-Image (e a atualização 2512) | Diffusers | ficheiros GGUF ou o repositório; guidance real | sim / sim (Apache 2.0) |
| Qwen-Image 2.1 | Diffusers (diffusers 0.41, Definições → Runtimes → Atualizar); uma importação própria também MLX a partir de 36 GB (texto para imagem; calculado, não medido) | ficheiros GGUF ou o repositório; gera e edita | não / não (Qwen Research License) |
| Z-Image (Z-Image-Turbo, Z-Image Base, fine-tunes) | Diffusers; o repositório também MLX (texto para imagem); Z-Image Turbo também como pacote MLX pronto em 4 bits (texto para imagem) | Turbo: 9 passos sem guidance; Base: cerca de 30 passos com guidance 3–5 e prompt negativo (o nome ou o modelo base do Civitai indica qual; guidance até 1 fica desativada); safetensors (também FP8) e GGUF, os ficheiros únicos recebem o codificador de texto Qwen3 e o VAE do repositório Turbo ou Base; imagem para imagem e inpainting com Diffusers. Testado num M2 com 24 GB: Turbo cerca de 5½ minutos por imagem a 1024 px com MLX (8 bits), 6½ com Diffusers; Base cerca de 33 minutos com 30 passos e guidance (MLX); LoRAs com nomes do kohya e do ComfyUI nos dois runtimes | sim / sim (Apache 2.0) |
| Krea 2 | MLX | | com condições (receitas abaixo de USD 1 milhão, filtro de conteúdo obrigatório) |
| FLUX 3 Image Klein (destilado, Base) | MLX (flux3-mlx) | o repositório da Black Forest Labs (18,9 GB de transferência, cerca de 19 GB de RAM) ou os repositórios MLX da VisualInference em 6 bits (8,4 GB, funciona em Macs de 16 GB) e 8 bits (9,6 GB); destilado: 16 passos sem guidance, Base: 50 passos com guidance 3,5; imagem para imagem usa a imagem como referência; LoRAs nos nomes da Black Forest Labs, diffusers e kohya; cerca de 6 minutos por imagem a 1024 px num M2 com 24 GB | não / com condições (receitas abaixo de USD 5 milhões, filtro de conteúdo e indicação de IA) |
| Ideogram 4 | MLX | recusa nudez por si próprio | não / não |
| Anima | ComfyUI | | não / sim |
| Lumina 2 (NetaYume, Neta Lumina) | ComfyUI | o prompt de sistema que o modelo espera é colocado automaticamente antes do prompt (os fine-tunes de anime usam o seu); cerca de 30 s por passo a 1024 px num M2 com 24 GB | sim / sim (Apache 2.0) |
| ERNIE-Image (Turbo, SFT) | MLX | forte em texto nas imagens, cartazes e banda desenhada; Turbo 8 passos sem guidance, cerca de 6 minutos por imagem a 1024 px (4 bits) num M2 com 24 GB; o seu próprio melhorador de prompt a pedido (opção Melhorador de prompt ao lado de Gerar, 7,7 GB transferidos uma vez); texto para imagem | sim / sim (Apache 2.0) |
| Fibo 2.0 Edit Turbo (também Dev) | ComfyUI; MLX (8 bits) | o modelo de 8B da Bria AI; o Qwen3-VL 4B lê o prompt e a imagem (8 bits, no CPU), o transformer em 8 bits, calculado em float16; edita uma imagem segundo uma instrução (Imagem para imagem), só dentro de uma máscara (Inpainting, AI Canvas) e pinta imagens novas, 4 passos sem guidance (Dev: 50 passos, guidance 5, duas passagens por passo: cerca de uma hora por imagem nova e duas por edição): cerca de 6 minutos por edição e 3 por imagem nova a 1024 px num M2 com 24 GB; uma edição precisa de cerca de 14,5 GB, por isso não é para Macs com 16 GB; aí corre a versão MLX (ficheiros de 8 bits da mflux-community: cerca de 11 GB, o codificador de texto só para o prompt, cerca de 7 minutos por edição); até quatro imagens em conjunto (Mais imagens), LoRAs no formato do diffusers ou do ComfyUI (cada runtime recebe o seu, convertido uma vez) | não / não (CC BY-NC 4.0) |
| MOSS-Image (também a versão de 8 passos com DMD) | ComfyUI | texto nas imagens (inglês e chinês), cartazes e composições; o Qwen 3.5 9B lê o prompt (4 bits, no CPU), o transformer em 8 bits, calculado em float16 (tamanhos até 2048 px); as definições do fabricante: 50 passos, guidance 3, camada 22 omitida no ramo negativo, cerca de 48 s por passo a 1024 px num M2 com 24 GB (40 minutos por imagem); a versão de 8 passos sem guidance cerca de 4½ minutos; no máximo 8,4 GB em 16 GB; texto para imagem, imagem para imagem e LoRAs; composições como JSON (capítulo 3) | sim / sim (Apache 2.0) |
| Ming-Image 0.2 Design | ComfyUI | o modelo 6B da inclusionAI para design, cartazes e texto em imagens; o Ling-mini-2.0 lê o prompt (W4A8, 12,8 GB), a parte de imagem em 8 bits (os ficheiros da Comfy-Org; uma parte de imagem que importe, também GGUF, recebe o mesmo codificador de texto e VAE); as definições do fabricante: 12 passos, guidance 1, Euler; 1024 px com 16 e 24 GB, 2048 px a partir de 32 GB; cerca de 21,5 s por passo a 1024 px num Mac mini M4 com 16 GB (cerca de 7 minutos por imagem), onde o codificador de texto pode usar o swap; texto para imagem e imagem para imagem, sem LoRAs | sim / sim (MIT) |
| AuraFlow, Pony V7 | ComfyUI; o repositório Diffusers | no ComfyUI o transformer como GGUF (Q8_0 / Q4_0 do Pony); os prompts são completados até 768 tokens como no workflow do Pony; cerca de 50 s por passo a 1024 px num M2 com 24 GB; os repositórios (fal/AuraFlow-v0.3, purplesmartai/pony-v7-base) no Diffusers, aí em 8 bits com 16 GB; os LoRAs para ComfyUI funcionam nos dois | com condições (Pony License) |
| Wan 2.2 5B / 14B (vídeo) | ComfyUI | a partir de uma imagem inicial | sim / sim (Apache 2.0) |
| LTX-2.3 (vídeo com som) | MLX (ltx-2-mlx) | os ficheiros MLX de 4 bits de dgrauet (20,5 GB) e o Gemma 3 12B como modelo auxiliar (8,1 GB); a partir do prompt ou de uma imagem inicial, 1–5 s a 24 fps, destilado para 8 + 3 passos; cerca de 5 minutos para 2 s e 10 para 5 s em 896 × 512 num Mac mini M4 com 16 GB, no máximo 9,6 GB | com condições (menos de 10 milhões de dólares de receita) |
| LTX-2.5 (vídeo com som) | MLX (ltx-2-mlx) | o pacote MLX de 4 bits de dgrauet (30,2 GB, acesso restrito: aceitar a licença no Hugging Face, token de acesso), com o codificador de texto Gemma 4 dentro; a partir do prompt ou de uma imagem inicial, 1–20 s ou Automática, 24 ou 30 fps, até 720p, destilado para 8 + 3 passos; cerca de 5 minutos para 2 s, 8–10 para 5 s e 35–52 para 20 s (768 × 512 a 704 × 704) num Mac mini M4 com 16 GB, no máximo 9,7 GB | com condições (LTX-2.x Community License, menos de 10 milhões de dólares de receita) |

A página Licenças tem os termos completos. *Runtime preferido* nas Definições decide entre Diffusers e MLX quando
ambos podem executar um modelo.

### Nomes na app

O lápis num cartão (e no painel da LoRA) dá a um modelo ou LoRA um nome próprio, por exemplo
*Juggernaut XL – fotos* para `JuggernautXL_v7_f8_SDXL`. Só a app utiliza esse nome: nas listas de modelos, na barra de
tarefas, no histórico e na vista grande. A pasta e os ficheiros mantêm os nomes, pelo que as tarefas, o histórico e
*Usar estas definições* continuam a encontrar o modelo. O cartão mostra o nome da pasta por baixo do novo, e a pesquisa
encontra os dois nomes. Deixe o campo vazio e guarde para voltar ao nome da pasta. O nome é guardado como
`display_name` no `model.json` do modelo (`lora.json` para LoRAs), pelo que não se perde quando a app é reinstalada.

### LoRAs para um modelo

![LoRAs para um modelo](images/screenshots/pt-PT/lora_finder.jpg)

<img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> no cartão de um modelo lista LoRAs feitas para esse modelo no Civitai ou no Hugging Face, as mais
transferidas primeiro. **Encontrar LoRAs** por cima dos cartões faz o mesmo sem escolher primeiro um modelo. A lista
segue a base do modelo: um checkpoint Pony ou Illustrious recebe LoRAs de Pony ou Illustrious (com base no que o
Civitai diz sobre o checkpoint, ou no respetivo nome), um modelo FLUX.1 [dev] recebe LoRAs de FLUX.1 [dev], um modelo
FLUX.2 [klein] 9B recebe LoRAs de [klein] 9B. O menu ao lado da escolha da origem seleciona outra base, e o campo de
pesquisa (Return) restringe a lista.

Cada cartão mostra uma pré-visualização, os criadores, a base, transferências, gostos, palavras-gatilho, o tamanho e
uma linha sobre a licença. **Instalar** coloca a LoRA nas transferências no topo da página; depois aparece em LoRAs e
na página LoRA. Para um repositório do Hugging Face com vários ficheiros, o menu no cartão escolhe o ficheiro. Para uma LoRA ou um modelo do Civitai com várias versões, o menu **Versão** escolhe uma (nome, base, data; *para outra base*, *instalada*); imagem, palavras-gatilho e tamanho acompanham a escolha. Uma segunda versão de algo instalado fica ao lado, com a versão no nome. Algumas
LoRAs precisam de um token de acesso ou de uma licença aceite na respetiva página; o cartão indica-o. A seta abre a
página da LoRA no navegador.

Enquanto a nudez não for permitida (Definições → Conteúdo), as LoRAs e imagens para adultos ficam de fora: as que o
Civitai marca como adultas ou que têm etiquetas ou nomes desse tipo, e os repositórios do Hugging Face com a etiqueta
*not-for-all-audiences*. Com a nudez permitida, as pré-visualizações marcadas como adultas ficam desfocadas até
receberem um clique. As listas são lidas das páginas públicas dos dois sites sem token e guardadas durante dez minutos;
uma pesquisa não envia nada além da base e das palavras pesquisadas.

### Encontrar modelos

![Encontrar modelos](images/screenshots/pt-PT/model_finder.jpg)

**Encontrar modelos** acima dos cartões procura no Civitai ou no Hugging Face modelos completos feitos a partir de um
modelo base: checkpoints no Civitai, fine-tunes no Hugging Face (um repositório na estrutura do diffusers é
descarregado inteiro; caso contrário, o ficheiro de checkpoint do nível superior; o menu do cartão escolhe outro
ficheiro). O menu ao lado do seletor de origem escolhe a base, organizada nos principais grupos de modelos (Stable
Diffusion, SDXL, FLUX, Qwen-Image, Z-Image, Krea · Ideogram · ERNIE, Anima · Lumina · Pony V7, Wan); a lista de LoRAs usa os mesmos grupos. *Todos os modelos base*, a primeira opção e onde *Encontrar modelos* começa, pesquisa em todo o Civitai ou Hugging Face sem base; as palavras de pesquisa restringem.
ControlNets, IP-Adapters, upscalers e LoRAs que o Hugging Face também lista como fine-tunes ficam de fora. *Formatos de ficheiro* acima dos cartões explica o que bf16, fp8, GGUF, fp32, NF4 e semelhantes
significam num Mac e como a importação lida com cada um.

Os cartões são os mesmos das LoRAs: pré-visualização, autores, base, transferências, gostos, tamanho e licença.
A verificação da importação é executada para
cada cartão e indica a memória de que o modelo precisa; um modelo demasiado grande para a memória deste Mac fica
assinalado com *streaming do SSD* (o **!** laranja explica): é executado em streaming a partir do SSD, mais devagar,
com qualidade total. **Instalar** coloca o modelo nas transferências acima. Conteúdo para adultos é tratado como nas
LoRAs.

### Recomendados

![Modelos recomendados](images/screenshots/pt-PT/models_recommended.jpg)

**Recomendados** lista modelos testados, com o Mac mais pequeno em que cabem (*Mac a partir de … GB de
RAM*; em alguns pacotes, o mais pequeno em que foram testados) comparado com a memória deste Mac, e o tamanho da transferência. Um modelo que precisa de mais memória do que o Mac tem é assinalado como tal:

| Grupo | Modelos |
| --- | --- |
| **Modelos base** | Stable Diffusion 1.5 (+ Inpainting), SD 2.1, SDXL 1.0 (+ Inpainting), SDXL Turbo, SD 3.5 Medium / Large, FLUX.1 schnell (4/8 bits), Chroma1-Flash (rápido), Z-Image-Turbo, ERNIE-Image-Turbo, MOSS-Image, Ming-Image 0.2 Design, Fibo 2.0 Edit Turbo, FLUX.2 [klein] 4B / 9B, FLUX.2 [klein] 4B (MLX, 4 bit), Z-Image Turbo (MLX, 4 bit), LTX-2.3 / LTX-2.5 (vídeo) |
| **Modelos da comunidade** | GonzaLomo Chroma, DreamShaper 8, Realistic Vision 5.1, Counterfeit, DreamShaper XL Turbo, Juggernaut XL v9, RealVisXL V5.0, Animagine XL 4.0, NoobAI-XL 1.1, JANKU Illustrious XL, Anima Turbo, NetaYume Lumina v4, MOSS-Image 8-step (DMD) … |
| **Modelos explícitos** | só listados quando a nudez é permitida nas Definições |

Alguns modelos precisam de um token de acesso (Definições → Tokens de acesso) ou de uma licença aceite na respetiva
página no Hugging Face. A linha indica-o e tem uma ligação para a página. Aceitar a licença cabe ao utilizador; a app
nunca o faz em seu nome.

**Pacotes MLX em 4 bits**: *FLUX.2 [klein] 4B (MLX, 4 bit)* e *Z-Image Turbo (MLX, 4 bit)* são pacotes prontos em 4
bits da mflux-community (Apache 2.0) para o runtime MLX. Transferem 4,6 e 5,9 GB em vez dos modelos completos, nada é
convertido no Mac, e cabem num Mac com 16 GB. Só criam imagens a partir de texto, como indicam a etiqueta *Só texto
para imagem (MLX)* e o seu **ⓘ** no cartão: Imagem para imagem, Inpainting e a Tela de IA não os oferecem, e um
trabalho com uma imagem de partida, uma máscara, referências ou uma imagem de controlo para com um aviso. Para isso,
instale o modelo completo ao lado do pacote. Os Mac com Intel não os mostram. Num Mac mini M4 com 16 GB (MEASUREMENTS
7dk), o klein 4B ficou instalado em cerca de 50 s e criou uma imagem de 1024 px em 49 s (a primeira em 62 s, com o
carregamento), com 7,0 GB no máximo; o Z-Image Turbo ficou instalado em cerca de 55 s e precisou de 145 s por imagem
(a primeira 155 s), 8,3 GB no máximo. Por passo são tão rápidos como os modelos completos no MLX; o que poupam é o
primeiro arranque: a primeira imagem do Z-Image Turbo chegou 70 s mais cedo do que a partir do repositório completo de
16 bits.

### Adicionar

![Adicionar um modelo](images/screenshots/pt-PT/models_add.jpg)

**Adicionar** importa um modelo ou LoRA que não está na lista:

| Origem | Entrada |
| --- | --- |
| **Hugging Face** | repositório, por ex. `stabilityai/sdxl-turbo`, opcionalmente um ficheiro dele (`.safetensors`, `.gguf`) |
| **Civitai** | o URL da página do modelo (com `modelVersionId` para uma versão específica); ficheiros `.safetensors` e `.gguf` |
| **Ficheiro** | um ficheiro `.safetensors`, `.gguf` ou `.ckpt` no Mac |
| **Pasta** | uma pasta de modelo no formato diffusers ou uma pasta de modelo desta app. É utilizada no local e não é copiada. |

**Verificar** mostra, antes de qualquer transferência, o que é o modelo (modelo ou LoRA, arquitetura), o tamanho da
transferência, quanta memória precisa, se vai ser comprimido, se a licença tem de ser aceite antes, e as
palavras-gatilho de uma LoRA. Um repositório do Hugging Face sem um modelo completo (sem formato diffusers, só
ficheiros únicos, como quantizações GGUF) responde com a lista dos ficheiros de modelo e respetivos tamanhos; um clique
num ficheiro verifica esse ficheiro. **Transferir** (Hugging Face, Civitai) ou **Importar** (ficheiro, pasta) inicia-o
então; o campo do nome e o menu de compressão ao lado são opcionais.

O Qwen-Image 2.1 aparece marcado como *Só investigação* na verificação e no seu cartão; o **!** ao lado indica que a
sua licença (Qwen Research License) só permite investigação e avaliação: nem o modelo nem as suas imagens podem ser
usados comercialmente. As transferências do Hugging Face não usam o Xet, a transferência mais recente do Hugging Face:
com ele uma transferência ficou parada 26 minutos no Mac mini; sem ele os dois pacotes MLX (9,8 GB) chegaram em 2:14
min (MEASUREMENTS 7dk).

Com uma ligação do Civitai, a verificação também lista as versões do modelo: o menu verifica outra, e as versões que este Mac não consegue executar aparecem a cinzento com o motivo.

**A partir de uma página do Hugging Face**: uma ligação `vulkara://import/hf?repo=dono/nome` (a partir da 0.11.0,
por ex. «Use this model» no Hugging Face quando o VulKara lá estiver listado) abre Adicionar com o repositório
preenchido; só é verificado quando clica em Verificar, e a transferência só começa quando clica em Transferir. Se o
formulário já tiver outra entrada, o VulKara pergunta antes de a substituir; durante uma importação, a ligação não é
aplicada (um aviso indica-o). Qualquer outra ligação é ignorada.

O que acontece na importação:

- **Nomes**: sem um nome escolhido por si, a importação de um ficheiro recebe o nome do ficheiro, que muitas vezes
  indica a variante (`flux1-schnell-Q4_K_S`). Um ficheiro com nome genérico (`model.safetensors`,
  `pytorch_lora_weights.safetensors`, `adapter_model.safetensors` …) recebe antes o nome do repositório do
  Hugging Face.
- **Ficheiros já existentes**: codificadores de texto, VAEs e outras partes que outro modelo instalado já tem (o mesmo
  ficheiro, o mesmo tamanho) são ligados ou copiados de lá em vez de serem transferidos novamente. Um checkpoint Chroma
  de ficheiro único, por exemplo, utiliza o codificador de texto T5 e o VAE do FLUX.1.
- **Planeamento de memória**: o importador calcula de quanta memória o modelo precisa no máximo (*precisa de cerca de … GB de RAM* no
  cartão) e compara-a com a memória deste Mac menos a reserva (Definições → *Memória mantida livre para outras apps*).
  Quando não cabe, a **Compressão** armazena as partes grandes em 8 ou 4 bits; quando nem isso basta e o modelo o
  permite, é marcado para streaming do SSD (consulte abaixo). Um modelo que mesmo assim não cabe é marcado com *Precisa
  de mais memória do que este Mac tem*, e **Importar mesmo assim** importa-o de qualquer forma.
- **Por etapas**: antes do streaming, um modelo que não cabe ao lado do codificador de texto é executado por etapas:
  um prompt novo é codificado só com o codificador de texto (o modelo não está na memória entretanto) e depois o
  modelo é carregado em 8 bits e faz a imagem. Um prompt da cache de prompts não precisa de nenhum dos dois passos. É
  assim que o Qwen-Image 2.1 é executado num Mac de 16 GB: mais ou menos tão rápido como em streaming de 16 bits
  (1830 s em vez de 1700–1860 s a 1024 px e 40 passos), com menos memória e sem ler cerca de 380 GB do SSD por imagem.
  *Sempre* em Definições → Motor → *Carregar modelos grandes parte a parte a partir do SSD* faz streaming em 16 bits.
- **Em 4 bits**: antes do streaming, um modelo que não cabe nem em 16 nem em 8 bits mantém o denoiser na memória em 4
  bits (comprimido uma vez num processo próprio e guardado; a primeira imagem demora alguns minutos mais). No Mac mini de
  16 GB, o FLUX.1 dev a 768 px demorou 18,9 s por passo em vez de 34,4 s com streaming e o FLUX.2 [klein] 9B 17,0 em vez
  de 22,3 s, sem ler do SSD; a 1024 px os dois tão rápidos como com streaming. *Sempre* usa o streaming em 16 bits.
- **Streaming do SSD**: um modelo de 16 bits que não cabe na memória pode ser executado mesmo assim: o respetivo
  denoiser é gravado uma vez, bloco a bloco, na *Cache do streaming do SSD* (cerca do dobro do tamanho do modelo, na
  pasta do modelo ou na pasta definida nas Definições), e enquanto é gerada uma imagem cada bloco é carregado mesmo
  antes de ser executado. É lento, pois cada passo lê o denoiser inteiro do SSD, mas funciona onde nada mais cabe. Um
  SSD interno rápido é bem mais rápido do que um disco externo. Quando o codificador de texto sozinho não deixa espaço
  (Qwen-Image 2.1 num Mac com 16 GB), é comprimido uma vez (para 8 bits; para 4 bits só onde nem isso cabe) e guardado em cache; a primeira imagem demora
  por isso vários minutos a mais. Num Mac de 16 GB o pico de memória do Qwen-Image 2.1 (medido: cerca de 12,3 GB a 768²) ocorre ao codificar um prompt novo, quando o codificador de texto de 8 bits é carregado, não ao gerar a imagem (cerca de 10,7 GB); a compressão única carrega os pesos de 16 bits num processo separado e pode usar o swap durante algum tempo. O que o codificador de texto tira de um prompt fica guardado no disco (`prompt_cache` na pasta de dados do VulKara, até 2 GB, os menos usados saem primeiro): o mesmo prompt, também depois de reiniciar, deixa de precisar do codificador de texto. Os ficheiros GGUF (e os ficheiros FP8, que passam a GGUF na importação) também fazem
  streaming: na primeira vez, o ficheiro é descomprimido na cache de streaming, o que demora alguns minutos e ocupa
  tanto espaço em disco como o modelo de 16 bits.
- **O MLX passa para o Diffusers**: o runtime MLX não faz streaming. Quando tem memória a menos para um modelo
  FLUX.1, FLUX.2 [klein] ou Z-Image (por ex. FLUX.1 [dev] num Mac com 16 GB), a tarefa continua com o Diffusers, que
  faz o streaming do SSD; as tarefas seguintes com esse modelo vão diretamente para lá. O bloco da tarefa indica-o
  enquanto está a ser executada, as respetivas imagens levam um **ⓘ** que o mostra quando o cursor está sobre ele, e a
  vista grande e o histórico mostram-no como *Nota*. O Krea 2, que só o MLX executa, liberta o codificador de texto
  depois de ler o prompt num Mac pequeno: cabe em 16 GB, e um prompt novo volta a carregar o modelo. Isso demora cerca
  de 12 segundos, pois o modelo de 4 bits é guardado uma vez ao lado dele (`mlx_q4` na pasta do modelo, cerca de 9 GB)
  no primeiro arranque, quando o disco tem espaço. Z-Image, ERNIE-Image e FLUX.2 [klein] com MLX são guardados da mesma
  forma no primeiro arranque (`mlx_q8` ou `mlx_q4`; Z-Image Turbo de 8 bits cerca de 10 GB, klein 4B 4,3 GB): os
  arranques seguintes leem só isso (Z-Image Turbo num Mac mini M4: 10 em vez de 30 GB, a primeira imagem 188 em vez de
  214 segundos).
  Um Qwen-Image 2.1 importado pelo utilizador corre através do MLX só onde cabe: a partir de 36 GB, em 4 bits,
  libertando o codificador de texto depois do prompt (cerca de 26,5 GB no máximo com os 3 GB que comprovadamente precisa
  acima do plano; calculado, não medido). Com 16, 24 e 32 GB continua no Diffusers como antes, e o trabalho indica *Demasiado grande para o MLX neste Mac: a continuar com
  Diffusers*; num Mac mini M4 com 16 GB uma imagem de 768 px com 8 passos demorou aí 6:41 min (MEASUREMENTS 7dk).
  Através do MLX cria imagens a partir de texto; edições com uma imagem continuam no Diffusers. Um LoRA que o MLX não
  consegue aplicar também envia o trabalho para o Diffusers (*O MLX não consegue aplicar este LoRA: a continuar com
  Diffusers*).

  ![Nota no histórico: gerada com o Diffusers em vez do MLX](images/screenshots/pt-PT/history_note.jpg)

### Radar

![Radar de modelos](images/screenshots/pt-PT/models_radar.jpg)

**Radar** mostra modelos de imagem acabados de publicar e diz, para cada um, o que o VulKara faria com ele. Fica
desligado até o ligares (**Ligar** no separador, ou Definições → Privacidade). Depois procura uma vez por semana,
alguns segundos após o arranque e nunca enquanto se geram imagens; **Procurar agora** pergunta de imediato. Só lê
listas públicas:

- **Hugging Face**: os modelos de texto para imagem mais recentes e os em tendência, no formato diffusers, de ficheiro
  único, GGUF ou MLX. LoRAs e adaptadores ficam de fora; os ajustes finos e as quantizações de um modelo são contados
  nele (*3 derivados*) em vez de aparecerem um a um.
- **Comfy-Org** no Hugging Face: os repositórios deles com um modelo de difusão.
- **mflux**: os modelos novos das notas de versão no GitHub.
- **Civitai**: checkpoints sobre um modelo base que o VulKara ainda não conhece (um cartão por base, sem misturas de
  famílias conhecidas; sem conteúdo para adultos quando a nudez não está permitida nas Definições).

O separador começa com um cartão explicativo: o que é o radar, os três passos (*Ver*, *Verificar*, *Importar*),
quando procurou pela última vez, **Procurar agora** e uma legenda de todas as etapas. Por baixo, cada modelo tem
**uma só entrada**, mesmo que esteja em vários sítios (no autor, na Comfy-Org, no mflux ou no Civitai; as cópias de
outras contas são apenas contadas, não listadas). Uma entrada mostra o nome, a etapa, *Instalado* se tens o modelo, uma
frase sobre o que a etapa significa para ti, uma linha de dados (família, licença, número de fontes ou cópias) e os
botões **Infos**, **Verificar** (onde se aplica) e **Importar…**. Um clique no nome também abre as informações. **Verificar** só aparece em modelos ainda não recomendados cujo repositório original tem o formato Diffusers, nunca em cópias; num modelo recomendado, **Importar…** preenche o repositório recomendado. As etapas:

| Etapa | Significado |
| --- | --- |
| **Recomendado, medido com 16 GB** | em Recomendados e medido num Mac com 16 GB |
| **Recomendado, testado com 24 GB** | em Recomendados, testado num Mac com 24 GB |
| **A família funciona, este modelo não testado** | depois de **Verificar**: a importação aceitá-lo-ia; o resultado traz o plano de memória |
| **O runtime consegue, o VulKara ainda não** | uma família que o VulKara ainda não executa, ou uma novidade da Comfy-Org ou do mflux sem família do VulKara |
| **Não suportado** | depois de **Verificar**: o motivo que a importação deu |
| **Não verificado** · família | as etiquetas ou o modelo base indicam uma família; ainda nada foi verificado |
| **Desconhecido** | nenhuma família reconhecível |

Um nome ou uma etiqueta sozinhos nunca fazem um modelo "funcionar": no máximo *Não verificado*. **Verificar**
(modelos do Hugging Face com estrutura do Diffusers, ainda não recomendados) executa a verificação da importação sem
descarregar nada: lê a lista de ficheiros e os cabeçalhos dos ficheiros do modelo (poucos pedidos pequenos) e define *A
família funciona* ou *Não suportado*; o resultado fica guardado. Se a própria verificação falhar (sem ligação, licença
não aceite), a entrada mostra o erro e mantém a etapa. As entradas do Civitai não têm verificação (seria preciso
descarregar).

**Infos** abre uma janela própria, como a vista grande de uma imagem no Histórico, não uma página web: o nome e a
etapa, *O que isto significa para ti?*, *Do que se trata* (um texto curto da ficha do modelo, lido ao abrir a janela e
depois guardado; se a secção faltar, não foi possível lê-la), uma tabela de dados, *Onde está* (cada fonte com tipo e
nome, mais o número de cópias de outras contas), *Resultado da verificação com o VulKara* quando existir, e os botões
**Verificar**, **Importar…** e **Fechar**. **Importar…** leva a janela principal a Modelos → Adicionar com o nome do
modelo preenchido; nada é descarregado até iniciares lá a importação. **Verificar** na janela verifica a entrada da
lista. Um modelo instalado recebe a marca *Instalado*. As entradas ficam 60 dias. O separador mostra quando procurou
pela última vez. Sem ligação, a última lista fica e o separador diz que a última pesquisa não encontrou ligação. Num Mac
mini M4 a primeira pesquisa demorou cerca de 4 segundos e encontrou 59 modelos.

Até onde o radar olha para trás: a lista de modelos novos do Hugging Face contém cada envio de texto para imagem, incluindo LoRAs (cerca de 60 por dia em dezembro de 2026); o radar lê dela aproximadamente os últimos 8 dias, e os ficheiros GGUF novos (poucos LoRAs) de várias semanas. *Recomendado, testado com 24 GB* é verde como *medido com 16 GB*, mas com contorno. Se verificares um modelo na lista, uma janela de informações aberta dele mostra o resultado de imediato.

### Atualizações

![Atualizações de modelos](images/screenshots/pt-PT/models_updates.jpg)

**Atualizações** lista os modelos instalados (com o nome que a app mostra) que têm uma versão mais recente lá de onde vieram; o separador mostra
quantos. Está ligado por predefinição (Definições → Privacidade) e verifica uma vez por dia, alguns segundos após o
arranque e depois de cada importação (então só o modelo novo), nunca enquanto se geram imagens ou se instala algo; **Verificar agora** pergunta
de imediato. Da primeira vez que abres o separador, um aviso diz o que é consultado e leva à definição.

- **Hugging Face**: um modelo só conta como atualizado quando um dos seus ficheiros de modelo mudou no repositório: a
  importação (desde a 0.11.6) guarda a versão do repositório e os checksums dos ficheiros do modelo, e a verificação
  compara-os. Uma descrição alterada não é uma atualização. Importações antigas de ficheiro único comparam o checksum
  que guardaram, a menos que o ficheiro tenha sido convertido na importação (um ficheiro FP8 guardado como GGUF): o
  checksum é o do ficheiro convertido. Essas importações e as importações antigas de pasta não têm nada para comparar
  e aparecem em *Não verificáveis*, tal como modelos num repositório de acesso restrito que não responde sem token e
  páginas removidas.
- **Civitai**: uma versão mais recente do mesmo modelo (SafeTensor ou GGUF), também para um ficheiro importado do disco
  que a pesquisa pelo checksum associou no Civitai.

**Atualizar** importa a versão mais recente como qualquer importação (plano de memória, compressão, a regra dos 50 GB)
com o nome *Nome (data)*; o modelo antigo fica. Quando essa importação termina, esta versão deixa de ser oferecida ao modelo antigo e o VulKara pergunta se deve remover o
modelo antigo: OK move-o para o Lixo, Cancelar mantém os dois. **Ocultar** oculta esta versão; uma posterior volta a
aparecer. As LoRAs têm a sua própria verificação na página LoRA.
