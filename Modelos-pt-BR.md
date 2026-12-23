# Modelos

**Recomendados** começa pelo Mac em que roda (por exemplo *MacBook Pro (13-inch, M2, 2022) · 24 GB*); um modelo que
só cabe com streaming do SSD mostra *streaming do SSD* com um **!**.

A página Modelos tem cinco abas: **Instalados**, **Recomendados**, **Adicionar**, **Radar** e **Atualizações**. Downloads e importações rodam um
após o outro e aparecem no topo da página com o progresso. Modelos e LoRAs só são instalados enquanto o disco dos
modelos tiver pelo menos 50 GB livres; com menos, a importação é recusada e informa quanto está livre (os buscadores
marcam esses cartões e não os instalam). Um download que não recebe dados por 3 minutos é interrompido e tentado mais
uma vez; se travar de novo, a importação termina com um aviso para verificar a conexão com a internet (os arquivos já
completos são mantidos). Um download lento continua enquanto chegarem dados.

### Instalados

![Modelos instalados](images/screenshots/pt-BR/models.jpg)

#### Modelos auxiliares

![Modelos auxiliares](images/screenshots/pt-BR/models_helpers.jpg)

**Auxiliares** (ou *Todos*, abaixo dos modelos e LoRAs) mostra os modelos pequenos que as ferramentas do app usam, numa
cor própria, cada um com uma imagem do que faz: o **filtro de conteúdo** (nudez e estimativa de idade), **Restaurar**
(o LaMa preenche danos, o DDColor colore), **detecção de pose e profundidade** (DWPose, Depth Anything), os
**ControlNets** de cada família de modelos, o **Real-ESRGAN** para Ampliar e as **ferramentas de foto** de Melhorar. A
contagem diz quantos deles estão neste Mac.

- Cada um é baixado de qualquer forma quando for necessário pela primeira vez; **Baixar** o busca antes (útil antes de
  ficar offline).
- **Mover para a Lixeira** libera o espaço dele; ele volta na próxima vez que for necessário. O filtro de conteúdo é
  *Obrigatório*: ele verifica cada resultado e não pode ser removido.
- Cada auxiliar é baixado numa versão fixa e verificada (commit e SHA-256), nunca numa mais nova sem verificação; um
  que já tinha sido baixado antes é verificado uma vez.

**Instalados** lista tudo o que está neste Mac, agrupado por tipo: **Modelos de imagem**, **Modelos de vídeo** e
**LoRAs**, cada grupo com sua cor e sua contagem. *Todos / Modelos / LoRAs* e a busca restringem a lista. O cartão de
um modelo mostra a arquitetura e a memória de que ele precisa, *precisa de cerca de … GB de RAM (calculado)*: o (i) ao
lado explica que ela é calculada a partir do modelo com a sua compressão, mais uma reserva para o macOS e outros apps; o de uma LoRA, a família (e a sub-base) a que ela se
destina e as palavras-gatilho; e uma tag *ComfyUI* ou *Vídeo* quando se aplica. Os botões de um cartão:

- <img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> (só modelos): LoRAs para este modelo no Civitai ou no Hugging Face, veja [LoRAs para um modelo](#loras-para-um-modelo).
- a seta abre a página de origem no Hugging Face ou no Civitai;
- o lápis dá a ele um nome próprio no app, veja [Nomes no app](#nomes-no-app);
- **Mostrar no Finder** mostra a pasta dele, e **Mover para a Lixeira** o remove (ele pode ser recuperado da Lixeira).
  Um modelo adicionado como pasta no local só é desvinculado; os arquivos ficam onde estão.

### Modelos copiados de outro Mac

Uma importação decide pelo Mac em que roda: o plano de memória, se um arquivo FP8 é armazenado como GGUF de 8 bits, as
cópias comprimidas guardadas para depois. Uma pasta de modelo copiada de outro Mac (por exemplo, importada num Mac com
24 GB e copiada para um com 16 GB) não foi importada aqui, então não roda aqui: o cartão dela diz *Importado em outro
Mac* com um **!** que informa qual Mac (pela memória), e uma tarefa, uma incorporação ou um treinamento com ele é
recusado com o mesmo conselho. Dois botões no cartão:

- **Importar de novo** move a cópia para a Lixeira e importa o modelo de novo neste Mac a partir de onde veio, com o
  mesmo nome: o arquivo neste Mac (se ainda estiver no mesmo lugar), o repositório do Hugging Face ou a página do
  Civitai. Ele é verificado primeiro; um modelo que não pode ser importado aqui (grande demais para este Mac) fica como
  está.
- **Remover** o move para a Lixeira.

Sem o arquivo original (um arquivo que não está neste Mac, um modelo incorporado), só existe **Remover**: remova-o e
importe o modelo a partir do arquivo em **Adicionar**. Cada importação registra em `model.json` o Mac em que foi feita
(`imported_on`: um ID derivado do Mac, não o número de série nem o UUID, e a memória dele); importações mais antigas
são identificadas pela memória para a qual o plano foi feito.

**Modelos incompletos.** Um modelo cuja pasta não tem arquivos de pesos (uma importação cancelada ou arquivos apagados) leva no cartão *Incompleto – importar de novo ou remover* com um **!** que dá o motivo; uma tarefa, um embutir ou um treinamento com ele é recusado com uma frase clara em vez de um erro do motor. **Importar de novo** e **Remover** funcionam como descrito acima; sem origem conhecida só há **Remover**. Um modelo cujos arquivos estão num disco não conectado não é marcado.

**Memória no limite.** O Qwen-Image 2.1 (Diffusers) num Mac de 16 GB leva a etiqueta *Memória no limite*: o plano de memória inclui o pico ao ler um prompt novo (medido cerca de 12,3 GB, [Medições](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md) 7do), um pouco mais do que o plano deixa livre. O **!** explica, inclusive a conversão única para 8 bits na primeira execução, que usa o swap. Com 24 GB a etiqueta é calculada, não medida. Modelos importados antes a recebem pela verificação única da biblioteca na primeira execução desta versão.

### Famílias de modelos

| Família | Runtime | Observações | Modelo / imagens para uso comercial |
| --- | --- | --- | --- |
| Stable Diffusion 1.5, 2.x | Diffusers | também checkpoints de inpainting | sim / sim (Open RAIL, restrições de uso) |
| SDXL, incl. Turbo, Pony, Illustrious, NoobAI | Diffusers | LoRAs de Pony, Illustrious e NoobAI são diferenciadas das de SDXL comum; também checkpoints de inpainting (9 canais); um arquivo de checkpoint vira uma pasta do Diffusers uma vez (na importação; um importado antes, ao ser carregado pela primeira vez), que ao carregar precisa de menos swap com 16 GB | sim / sim (Open RAIL++) |
| Stable Diffusion 3.5 Medium / Large | Diffusers | | com condições (receita abaixo de USD 1 milhão) |
| FLUX.1 [schnell] / [dev] | Diffusers ou MLX | também arquivos GGUF | schnell sim / sim; dev não / sim |
| Chroma (Chroma1-HD, -Base, -Flash, fine-tunes) | Diffusers | guidance real com prompt negativo (duas passagens por passo, por isso mais lento que o FLUX.1; o Chroma1-Flash precisa de 12 passos e nenhuma guidance – cerca de 7 minutos por imagem a 1024 px num M2 com 24 GB, em vez de cerca de 52); calculado em float16 no M1/M2, cerca de 40 % mais rápido que bfloat16; safetensors e GGUF; arquivos únicos usam o T5 e o VAE do FLUX.1 | sim / sim (Apache 2.0) |
| FLUX.2 [klein] 4B / 9B, FLUX.2 [dev] | Diffusers; [klein] também MLX; [klein] 4B também como pacote MLX pronto em 4 bits (texto para imagem) | imagem para imagem usa a imagem como referência; LoRAs separadas por tamanho | 4B sim / sim; 9B e [dev] não / sim |
| Qwen-Image (e a atualização 2512) | Diffusers | arquivos GGUF ou o repositório; guidance real | sim / sim (Apache 2.0) |
| Qwen-Image 2.1 | Diffusers (diffusers 0.41, Ajustes → Runtimes → Atualizar); uma importação própria também MLX a partir de 36 GB (texto para imagem; calculado, não medido) | arquivos GGUF ou o repositório; gera e edita | não / não (Qwen Research License) |
| Z-Image (Z-Image-Turbo, Z-Image Base, fine-tunes) | Diffusers; o repositório também MLX (texto para imagem); Z-Image Turbo também como pacote MLX pronto em 4 bits (texto para imagem) | Turbo: 9 passos sem guidance; Base: cerca de 30 passos com guidance 3–5 e prompt negativo (o nome ou o modelo base do Civitai indica qual; guidance até 1 fica desativada); safetensors (também FP8) e GGUF, arquivos únicos recebem o codificador de texto Qwen3 e o VAE do repositório Turbo ou Base; imagem para imagem e inpainting com Diffusers. Testado num M2 com 24 GB: Turbo cerca de 5½ minutos por imagem a 1024 px com MLX (8 bits), 6½ com Diffusers; Base cerca de 33 minutos com 30 passos e guidance (MLX); LoRAs com nomes do kohya e do ComfyUI nos dois runtimes | sim / sim (Apache 2.0) |
| Krea 2 | MLX | | com condições (receita abaixo de USD 1 milhão, filtro de conteúdo obrigatório) |
| FLUX 3 Image Klein (destilado, Base) | MLX (flux3-mlx) | o repositório da Black Forest Labs (18,9 GB de download, cerca de 19 GB de RAM) ou os repositórios MLX da VisualInference em 6 bits (8,4 GB, roda em Macs de 16 GB) e 8 bits (9,6 GB); destilado: 16 passos sem guidance, Base: 50 passos com guidance 3,5; imagem para imagem usa a imagem como referência; LoRAs nos nomes da Black Forest Labs, diffusers e kohya; cerca de 6 minutos por imagem em 1024 px num M2 com 24 GB | não / com condições (receita abaixo de USD 5 milhões, filtro de conteúdo e indicação de IA) |
| Ideogram 4 | MLX | recusa nudez por conta própria | não / não |
| Anima | ComfyUI | | não / sim |
| Lumina 2 (NetaYume, Neta Lumina) | ComfyUI | o prompt de sistema que o modelo espera é colocado sozinho antes do prompt (os fine-tunes de anime usam o seu próprio); cerca de 30 s por passo a 1024 px num M2 com 24 GB | sim / sim (Apache 2.0) |
| ERNIE-Image (Turbo, SFT) | MLX | forte em texto nas imagens, pôsteres e quadrinhos; Turbo 8 passos sem guidance, cerca de 6 minutos por imagem a 1024 px (4 bits) num M2 com 24 GB; seu próprio aprimorador de prompt sob demanda (opção Aprimorador de prompt ao lado de Gerar, 7,7 GB baixados uma vez); texto para imagem | sim / sim (Apache 2.0) |
| Fibo 2.0 Edit Turbo (também Dev) | ComfyUI; MLX (8 bits) | o modelo de 8B da Bria AI; o Qwen3-VL 4B lê o prompt e a imagem (8 bits, na CPU), o transformer em 8 bits, calculado em float16; edita uma imagem seguindo uma instrução (Imagem para imagem), só dentro de uma máscara (Inpainting, AI Canvas) e pinta imagens novas, 4 passos sem guidance (Dev: 50 passos, guidance 5, duas passagens por passo: cerca de uma hora por imagem nova e duas por edição): cerca de 6 minutos por edição e 3 por imagem nova a 1024 px em um M2 com 24 GB; uma edição precisa de cerca de 14,5 GB, então não é para Macs com 16 GB; lá roda a versão MLX (arquivos de 8 bits da mflux-community: cerca de 11 GB, o codificador de texto só para o prompt, cerca de 7 minutos por edição); até quatro imagens juntas (Mais imagens), LoRAs no formato do diffusers ou do ComfyUI (cada runtime recebe o seu, convertido uma vez) | não / não (CC BY-NC 4.0) |
| MOSS-Image (também a versão de 8 passos com DMD) | ComfyUI | texto nas imagens (inglês e chinês), pôsteres e layouts; o Qwen 3.5 9B lê o prompt (4 bits, na CPU), o transformer em 8 bits, calculado em float16 (tamanhos até 2048 px); as configurações do fabricante: 50 passos, guidance 3, camada 22 omitida no ramo negativo, cerca de 48 s por passo a 1024 px num M2 com 24 GB (40 minutos por imagem); a versão de 8 passos sem guidance cerca de 4½ minutos; no máximo 8,4 GB em 16 GB; texto para imagem, imagem para imagem e LoRAs; layouts como JSON (capítulo 3) | sim / sim (Apache 2.0) |
| Ming-Image 0.2 Design | ComfyUI | o modelo 6B da inclusionAI para design, pôsteres e texto em imagens; o Ling-mini-2.0 lê o prompt (W4A8, 12,8 GB), a parte de imagem em 8 bits (os arquivos da Comfy-Org; uma parte de imagem que você mesmo importa, também GGUF, recebe o mesmo codificador de texto e VAE); os ajustes do fabricante: 12 passos, guidance 1, Euler; 1024 px com 16 e 24 GB, 2048 px a partir de 32 GB; cerca de 21,5 s por passo a 1024 px num Mac mini M4 com 16 GB (cerca de 7 minutos por imagem), onde o codificador de texto pode usar o swap; texto para imagem e imagem para imagem, sem LoRAs | sim / sim (MIT) |
| AuraFlow, Pony V7 | ComfyUI; o repositório Diffusers | no ComfyUI o transformer como GGUF (Q8_0 / Q4_0 do Pony); os prompts são completados até 768 tokens como no workflow do Pony; cerca de 50 s por passo a 1024 px num M2 com 24 GB; os repositórios (fal/AuraFlow-v0.3, purplesmartai/pony-v7-base) no Diffusers, lá em 8 bits com 16 GB; os LoRAs para ComfyUI funcionam nos dois | com condições (Pony License) |
| Wan 2.2 5B / 14B (vídeo) | ComfyUI | a partir de uma imagem inicial | sim / sim (Apache 2.0) |
| LTX-2.3 (vídeo com som) | MLX (ltx-2-mlx) | os arquivos MLX de 4 bits de dgrauet (20,5 GB) e o Gemma 3 12B como modelo auxiliar (8,1 GB); a partir do prompt ou de uma imagem inicial, 1–5 s a 24 fps, destilado para 8 + 3 passos; cerca de 5 minutos para 2 s e 10 para 5 s em 896 × 512 num Mac mini M4 com 16 GB, no máximo 9,6 GB | com condições (menos de US$ 10 milhões de receita) |
| LTX-2.5 (vídeo com som) | MLX (ltx-2-mlx) | o pacote MLX de 4 bits de dgrauet (30,2 GB, acesso restrito: aceitar a licença no Hugging Face, token de acesso), com o codificador de texto Gemma 4 dentro; a partir do prompt ou de uma imagem inicial, 1–20 s ou Automática, 24 ou 30 fps, até 720p, destilado para 8 + 3 passos; cerca de 5 minutos para 2 s, 8–10 para 5 s e 35–52 para 20 s (768 × 512 a 704 × 704) num Mac mini M4 com 16 GB, no máximo 9,7 GB | com condições (LTX-2.x Community License, menos de US$ 10 milhões de receita) |

A página Licenças tem os termos completos. *Runtime preferido* em Ajustes decide entre Diffusers e MLX quando os dois
podem executar um modelo.

### Nomes no app

O lápis num cartão (e no painel da LoRA) dá a um modelo ou LoRA um nome próprio, por exemplo
*Juggernaut XL – fotos* para `JuggernautXL_v7_f8_SDXL`. Só o app usa esse nome: nas listas de modelos, na barra de
tarefas, no histórico e na visualização grande. A pasta e os arquivos mantêm os nomes, então tarefas, o histórico e
*Usar estes ajustes* continuam encontrando o modelo. O cartão mostra o nome da pasta abaixo do novo, e a busca encontra
os dois nomes. Deixe o campo vazio e salve para voltar ao nome da pasta. O nome é guardado como `display_name` no
`model.json` do modelo (`lora.json` para LoRAs), então não se perde quando o app é instalado de novo.

### LoRAs para um modelo

![LoRAs para um modelo](images/screenshots/pt-BR/lora_finder.jpg)

<img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> no cartão de um modelo lista LoRAs feitas para esse modelo no Civitai ou no Hugging Face, as mais baixadas
primeiro. **Encontrar LoRAs** acima dos cartões faz o mesmo sem escolher um modelo antes. A lista segue a base do
modelo: um checkpoint Pony ou Illustrious recebe LoRAs de Pony ou Illustrious (com base no que o Civitai diz sobre o
checkpoint, ou no nome dele), um modelo FLUX.1 [dev] recebe LoRAs de FLUX.1 [dev], um modelo FLUX.2 [klein] 9B recebe
LoRAs de [klein] 9B. O menu ao lado da escolha de origem seleciona outra base, e o campo de busca (Return) restringe a
lista.

Cada cartão mostra uma prévia, os criadores, a base, downloads, curtidas, palavras-gatilho, o tamanho e uma linha sobre
a licença. **Instalar** coloca a LoRA nos downloads no topo da página; depois ela aparece em LoRAs e na página LoRA.
Para um repositório do Hugging Face com vários arquivos, o menu no cartão escolhe o arquivo. Para uma LoRA ou um modelo do Civitai com várias versões, o menu **Versão** escolhe uma (nome, base, data; *para outra base*, *instalada*); imagem, palavras-gatilho e tamanho acompanham a escolha. Uma segunda versão de algo instalado fica ao lado, com a versão no nome. Algumas LoRAs precisam de
um token de acesso ou de uma licença aceita na página delas; o cartão informa isso. A seta abre a página da LoRA no
navegador.

Enquanto a nudez não é permitida (Ajustes → Conteúdo), LoRAs e imagens para adultos ficam de fora: as que o Civitai
marca como adultas ou que têm tags ou nomes assim, e repositórios do Hugging Face com a tag *not-for-all-audiences*.
Com a nudez permitida, prévias marcadas como adultas ficam desfocadas até receberem um clique. As listas são lidas das
páginas públicas dos dois sites sem token e guardadas por dez minutos; uma busca não envia nada além da base e das
palavras buscadas.

### Encontrar modelos

![Encontrar modelos](images/screenshots/pt-BR/model_finder.jpg)

**Encontrar modelos** acima dos cartões procura no Civitai ou no Hugging Face modelos completos feitos a partir de um
modelo base: checkpoints no Civitai, fine-tunes no Hugging Face (um repositório na estrutura do diffusers é baixado
inteiro; senão, o arquivo de checkpoint do nível superior; o menu do cartão escolhe outro arquivo). O menu ao lado
do seletor de fonte escolhe a base, organizada nos principais grupos de modelos (Stable Diffusion, SDXL, FLUX,
Qwen-Image, Z-Image, Krea · Ideogram · ERNIE, Anima · Lumina · Pony V7, Wan); a lista de LoRAs usa os mesmos grupos. *Todos os modelos base*, a primeira opção e onde *Encontrar modelos* começa, busca em todo o Civitai ou Hugging Face sem base; as palavras de busca restringem. ControlNets, IP-Adapters,
upscalers e LoRAs que o Hugging Face também lista como fine-tunes ficam de fora. *Formatos de arquivo* acima dos cartões explica o que bf16, fp8, GGUF, fp32, NF4 e semelhantes
significam num Mac e como a importação lida com cada um.

Os cartões são os mesmos das LoRAs: prévia, autores, base, downloads, curtidas, tamanho e licença. A verificação da
importação roda para cada cartão e mostra a memória que o modelo precisa; um modelo grande demais para a memória
deste Mac fica marcado com *streaming do SSD* (o **!** laranja explica): ele roda em streaming a partir do SSD, mais
devagar, com qualidade total. **Instalar** coloca o modelo nos downloads acima. Conteúdo adulto é tratado como nas LoRAs.

### Recomendados

![Modelos recomendados](images/screenshots/pt-BR/models_recommended.jpg)

**Recomendados** lista modelos testados, com o menor Mac em que cabem (*Mac a partir de … GB de RAM*; em alguns pacotes, o menor em que foram testados)
comparado à memória deste Mac, e o tamanho do download. Um modelo que precisa de mais memória do que o Mac tem é marcado assim:

| Grupo | Modelos |
| --- | --- |
| **Modelos base** | Stable Diffusion 1.5 (+ Inpainting), SD 2.1, SDXL 1.0 (+ Inpainting), SDXL Turbo, SD 3.5 Medium / Large, FLUX.1 schnell (4/8 bits), Chroma1-Flash (rápido), Z-Image-Turbo, ERNIE-Image-Turbo, MOSS-Image, Ming-Image 0.2 Design, Fibo 2.0 Edit Turbo, FLUX.2 [klein] 4B / 9B, FLUX.2 [klein] 4B (MLX, 4 bit), Z-Image Turbo (MLX, 4 bit), LTX-2.3 / LTX-2.5 (vídeo) |
| **Modelos da comunidade** | GonzaLomo Chroma, DreamShaper 8, Realistic Vision 5.1, Counterfeit, DreamShaper XL Turbo, Juggernaut XL v9, RealVisXL V5.0, Animagine XL 4.0, NoobAI-XL 1.1, JANKU Illustrious XL, Anima Turbo, NetaYume Lumina v4, MOSS-Image 8-step (DMD) … |
| **Modelos explícitos** | só listados quando a nudez é permitida em Ajustes |

Alguns modelos precisam de um token de acesso (Ajustes → Tokens de acesso) ou de uma licença aceita na página deles no
Hugging Face. A linha informa isso e tem um link para a página. Aceitar a licença cabe a você; o app nunca faz isso por
você.

**Pacotes MLX em 4 bits**: *FLUX.2 [klein] 4B (MLX, 4 bit)* e *Z-Image Turbo (MLX, 4 bit)* são pacotes prontos em 4
bits da mflux-community (Apache 2.0) para o runtime MLX. Eles baixam 4,6 e 5,9 GB em vez dos modelos completos, nada é
convertido no Mac, e cabem num Mac com 16 GB. Eles só criam imagens a partir de texto, como dizem a etiqueta *Só texto
para imagem (MLX)* e o seu **ⓘ** no cartão: Imagem para imagem, Inpainting e a Tela de IA não os oferecem, e um
trabalho com uma imagem de partida, uma máscara, referências ou uma imagem de controle para com um aviso. Para isso,
instale o modelo completo ao lado do pacote. Os Macs com Intel não os mostram. Num Mac mini M4 com 16 GB (MEASUREMENTS
7dk), o klein 4B foi instalado em cerca de 50 s e criou uma imagem de 1024 px em 49 s (a primeira em 62 s, com o
carregamento), com 7,0 GB no máximo; o Z-Image Turbo foi instalado em cerca de 55 s e levou 145 s por imagem (a
primeira 155 s), 8,3 GB no máximo. Por passo eles são tão rápidos quanto os modelos completos no MLX; o que economizam
é a primeira inicialização: a primeira imagem do Z-Image Turbo saiu 70 s antes do que a partir do repositório completo
de 16 bits.

### Adicionar

![Adicionar um modelo](images/screenshots/pt-BR/models_add.jpg)

**Adicionar** importa um modelo ou LoRA que não está na lista:

| Origem | Entrada |
| --- | --- |
| **Hugging Face** | repositório, por ex. `stabilityai/sdxl-turbo`, opcionalmente um arquivo dele (`.safetensors`, `.gguf`) |
| **Civitai** | a URL da página do modelo (com `modelVersionId` para uma versão específica); arquivos `.safetensors` e `.gguf` |
| **Arquivo** | um arquivo `.safetensors`, `.gguf` ou `.ckpt` no Mac |
| **Pasta** | uma pasta de modelo no formato diffusers ou uma pasta de modelo deste app. Ela é usada no local e não é copiada. |

**Verificar** mostra, antes de qualquer download, o que é o modelo (modelo ou LoRA, arquitetura), o tamanho do
download, quanta memória ele precisa, se será comprimido, se a licença precisa ser aceita antes, e as palavras-gatilho
de uma LoRA. Um repositório do Hugging Face sem um modelo completo (sem formato diffusers, só arquivos únicos, como
quantizações GGUF) responde com a lista dos arquivos de modelo e seus tamanhos; um clique num arquivo verifica esse
arquivo. **Baixar** (Hugging Face, Civitai) ou **Importar** (arquivo, pasta) então o inicia; o campo de nome e o menu de
compressão ao lado são opcionais.

O Qwen-Image 2.1 aparece marcado como *Só pesquisa* na verificação e no seu cartão; o **!** ao lado diz que a sua
licença (Qwen Research License) só permite pesquisa e avaliação: nem o modelo nem as suas imagens podem ser usados
comercialmente. Os downloads do Hugging Face não usam o Xet, a transferência mais nova do Hugging Face: com ele um
download ficou parado 26 minutos no Mac mini; sem ele os dois pacotes MLX (9,8 GB) chegaram em 2:14 min (MEASUREMENTS
7dk).

Com um link do Civitai, a verificação também lista as versões do modelo: o menu verifica outra, e versões que este Mac não consegue executar aparecem em cinza com o motivo.

**De uma página do Hugging Face**: um link `vulkara://import/hf?repo=dono/nome` (a partir da 0.11.0, por ex.
“Use this model” no Hugging Face quando o VulKara estiver listado lá) abre Adicionar com o repositório preenchido; ele
só é verificado quando você clica em Verificar, e o download só começa quando você clica em Baixar. Se o formulário já
tiver outra entrada, o VulKara pergunta antes de substituí-la; durante uma importação, o link não é aplicado (um aviso
informa). Qualquer outro link é ignorado.

O que acontece na importação:

- **Nomes**: sem um nome escolhido por você, a importação de um arquivo recebe o nome do arquivo, que muitas vezes
  indica a variante (`flux1-schnell-Q4_K_S`). Um arquivo com nome genérico (`model.safetensors`,
  `pytorch_lora_weights.safetensors`, `adapter_model.safetensors` …) recebe em vez disso o nome do repositório do
  Hugging Face.
- **Arquivos já existentes**: codificadores de texto, VAEs e outras partes que outro modelo instalado já tem (o mesmo
  arquivo, o mesmo tamanho) são vinculados ou copiados de lá em vez de serem baixados de novo. Um checkpoint Chroma de
  arquivo único, por exemplo, usa o codificador de texto T5 e o VAE do FLUX.1.
- **Planejamento de memória**: o importador calcula de quanta memória o modelo precisa no máximo (*precisa de cerca de … GB de RAM* no
  cartão) e compara com a memória deste Mac menos a reserva (Ajustes → *Memória mantida livre para outros apps*).
  Quando não cabe, a **Compressão** armazena partes grandes em 8 ou 4 bits; quando nem isso basta e o modelo permite, ele
  é marcado para streaming do SSD (veja abaixo). Um modelo que ainda assim não cabe é marcado com *Precisa de mais
  memória do que este Mac tem*, e **Importar mesmo assim** o importa de qualquer forma.
- **Em etapas**: antes do streaming, um modelo que não cabe junto com o codificador de texto roda em etapas: um prompt
  novo é codificado só com o codificador de texto (o modelo não fica na memória enquanto isso) e depois o modelo é
  carregado em 8 bits e faz a imagem. Um prompt do cache de prompts não precisa de nenhum dos dois passos. É assim que
  o Qwen-Image 2.1 roda num Mac de 16 GB: mais ou menos tão rápido quanto em streaming de 16 bits (1830 s em vez de
  1700–1860 s a 1024 px e 40 passos), com menos memória e sem ler cerca de 380 GB do SSD por imagem. *Sempre* em
  Ajustes → Motor → *Carregar modelos grandes parte por parte do SSD* faz streaming em 16 bits no lugar disso.
- **Em 4 bits**: antes do streaming, um modelo que não cabe nem em 16 nem em 8 bits mantém o denoiser na memória em 4
  bits (comprimido uma vez num processo próprio e guardado; a primeira imagem leva alguns minutos a mais). No Mac mini de
  16 GB, o FLUX.1 dev a 768 px levou 18,9 s por passo em vez de 34,4 s com streaming e o FLUX.2 [klein] 9B 17,0 em vez
  de 22,3 s, sem ler do SSD; a 1024 px os dois tão rápidos quanto com streaming. *Sempre* usa o streaming em 16 bits.
- **Streaming do SSD**: um modelo de 16 bits que não cabe na memória pode rodar mesmo assim: o denoiser dele é gravado
  uma vez, bloco por bloco, no *Cache do streaming do SSD* (cerca do dobro do tamanho do modelo, na pasta do modelo ou
  na pasta definida em Ajustes), e enquanto uma imagem é gerada cada bloco é carregado logo antes de rodar. É lento,
  pois cada passo lê o denoiser inteiro do SSD, mas roda onde nada mais cabe. Um SSD interno rápido é bem mais rápido
  que um disco externo. Quando o codificador de texto sozinho não deixa espaço (Qwen-Image 2.1 num Mac com 16 GB), ele
  é comprimido uma vez (para 8 bits; para 4 bits só onde nem isso cabe) e guardado em cache; a primeira imagem leva vários minutos a mais por isso. Num Mac de 16 GB o pico de memória do Qwen-Image 2.1 (medido: cerca de 12,3 GB a 768²) ocorre ao codificar um prompt novo, quando o codificador de texto de 8 bits é carregado, não ao gerar a imagem (cerca de 10,7 GB); a compressão única carrega os pesos de 16 bits num processo separado e pode usar o swap por um tempo. O que o codificador de texto tira de um prompt fica guardado no disco (`prompt_cache` na pasta de dados do VulKara, até 2 GB, os menos usados saem primeiro): o mesmo prompt, também depois de reiniciar, não precisa mais do codificador de texto. Arquivos
  GGUF (e arquivos FP8, que viram GGUF na importação) também fazem streaming: na primeira vez, o arquivo é
  descompactado no cache de streaming, o que leva alguns minutos e ocupa tanto espaço em disco quanto o modelo de 16
  bits.
- **O MLX passa para o Diffusers**: o runtime MLX não faz streaming. Quando ele tem memória de menos para um modelo
  FLUX.1, FLUX.2 [klein] ou Z-Image (por ex. FLUX.1 [dev] num Mac com 16 GB), a tarefa continua com o Diffusers, que
  faz o streaming do SSD; as tarefas seguintes com esse modelo vão direto para lá. O bloco da tarefa informa isso
  enquanto ela roda, as imagens dela levam um **ⓘ** que mostra isso quando o ponteiro está sobre ele, e a visualização
  grande e o histórico mostram isso como *Nota*. O Krea 2, que só o MLX executa, libera o codificador de texto
  depois de ler o prompt num Mac pequeno: ele cabe em 16 GB, e um prompt novo carrega o modelo de novo. Isso leva cerca
  de 12 segundos, pois o modelo de 4 bits é salvo uma vez ao lado dele (`mlx_q4` na pasta do modelo, cerca de 9 GB) na
  primeira inicialização, quando o disco tem espaço. Z-Image, ERNIE-Image e FLUX.2 [klein] com MLX são salvos do mesmo
  jeito na primeira inicialização (`mlx_q8` ou `mlx_q4`; Z-Image Turbo de 8 bits cerca de 10 GB, klein 4B 4,3 GB): as
  inicializações seguintes leem só isso (Z-Image Turbo num Mac mini M4: 10 em vez de 30 GB, a primeira imagem 188 em vez
  de 214 segundos).
  Um Qwen-Image 2.1 importado por você roda pelo MLX só onde cabe: a partir de 36 GB, em 4 bits, liberando o
  codificador de texto depois do prompt (cerca de 26,5 GB no máximo com os 3 GB que ele comprovadamente precisa acima
  do plano; calculado, não medido). Com 16, 24 e 32 GB ele
  continua no Diffusers como antes, e o trabalho diz *Grande demais para o MLX neste Mac: continuando com Diffusers*;
  num Mac mini M4 com 16 GB uma imagem de 768 px com 8 passos levou ali 6:41 min (MEASUREMENTS 7dk). Pelo MLX ele cria
  imagens a partir de texto; edições com uma imagem continuam no Diffusers. Um LoRA que o MLX não consegue aplicar
  também manda o trabalho para o Diffusers (*O MLX não consegue aplicar este LoRA: continuando com Diffusers*).

  ![Nota no histórico: gerada com o Diffusers em vez do MLX](images/screenshots/pt-BR/history_note.jpg)

### Radar

![Radar de modelos](images/screenshots/pt-BR/models_radar.jpg)

**Radar** mostra modelos de imagem recém-publicados e diz, para cada um, o que o VulKara faria com ele. Fica desligado
até você ligá-lo (**Ligar** na aba, ou Ajustes → Privacidade). Aí ele procura uma vez por semana, alguns segundos
depois de abrir o app e nunca enquanto imagens são geradas; **Procurar agora** pergunta na hora. Ele só lê listas
públicas:

- **Hugging Face**: os modelos de texto para imagem mais novos e os em alta, no formato diffusers, de arquivo único,
  GGUF ou MLX. LoRAs e adaptadores ficam de fora; ajustes finos e quantizações de um modelo são contados nele
  (*3 derivados*) em vez de aparecerem um a um.
- **Comfy-Org** no Hugging Face: os repositórios deles com um modelo de difusão.
- **mflux**: os modelos novos das notas de versão no GitHub.
- **Civitai**: checkpoints sobre um modelo base que o VulKara ainda não conhece (um cartão por base, sem misturas de
  famílias conhecidas; sem conteúdo adulto quando nudez não está permitida nos Ajustes).

A aba começa com um cartão explicativo: o que é o radar, os três passos (*Ver*, *Verificar*, *Importar*), quando
procurou pela última vez, **Procurar agora** e uma legenda de todas as etapas. Abaixo, cada modelo tem **uma só
entrada**, mesmo que esteja em vários lugares (no autor, na Comfy-Org, no mflux ou no Civitai; cópias de outras contas
são apenas contadas, não listadas). Uma entrada mostra o nome, a etapa, *Instalado* se você tem o modelo, uma frase
sobre o que a etapa significa para você, uma linha de dados (família, licença, número de fontes ou cópias) e os
botões **Infos**, **Verificar** (onde cabe) e **Importar…**. Um clique no nome também abre as informações. **Verificar** só aparece em modelos ainda não recomendados cujo repositório original tem o formato Diffusers, nunca em cópias; em um modelo recomendado, **Importar…** preenche o repositório recomendado. As etapas:

| Etapa | Significado |
| --- | --- |
| **Recomendado, medido com 16 GB** | em Recomendados e medido num Mac com 16 GB |
| **Recomendado, testado com 24 GB** | em Recomendados, testado num Mac com 24 GB |
| **A família funciona, este modelo não testado** | depois de **Verificar**: a importação o aceitaria; o resultado traz o plano de memória |
| **O runtime consegue, o VulKara ainda não** | uma família que o VulKara ainda não roda, ou uma novidade da Comfy-Org ou do mflux sem família do VulKara |
| **Não suportado** | depois de **Verificar**: o motivo que a importação deu |
| **Não verificado** · família | as tags ou o modelo base indicam uma família; nada foi verificado ainda |
| **Desconhecido** | nenhuma família reconhecível |

Um nome ou uma tag sozinhos nunca fazem um modelo "funcionar": no máximo *Não verificado*. **Verificar** (modelos do
Hugging Face com estrutura do Diffusers, ainda não recomendados) roda a verificação da importação sem baixar nada: lê
a lista de arquivos e os cabeçalhos dos arquivos do modelo (poucas requisições pequenas) e define *A família funciona*
ou *Não suportado*; o resultado fica guardado. Se a própria verificação falhar (sem conexão, licença não aceita), a
entrada mostra o erro e mantém a etapa. Entradas do Civitai não têm verificação (seria preciso baixar).

**Infos** abre uma janela própria, como a visualização grande de uma imagem no Histórico, não uma página da web: o
nome e a etapa, *O que isso significa para você?*, *Do que se trata* (um texto curto da ficha do modelo, lido ao abrir
a janela e depois guardado; se a seção faltar, não foi possível lê-la), uma tabela de dados, *Onde está* (cada fonte
com tipo e nome, mais o número de cópias de outras contas), *Resultado da verificação com o VulKara* quando existir, e
os botões **Verificar**, **Importar…** e **Fechar**. **Importar…** leva a janela principal a Modelos → Adicionar com o
nome do modelo preenchido; nada é baixado até você iniciar a importação lá. **Verificar** na janela verifica a entrada
da lista. Um modelo instalado recebe a marca *Instalado*. As entradas ficam 60 dias. A aba mostra quando procurou pela
última vez. Sem conexão, a última lista fica e a aba diz que a última busca não encontrou conexão. Num Mac mini M4 a
primeira busca levou uns 4 segundos e encontrou 59 modelos.

Até onde o radar olha para trás: a lista de modelos novos do Hugging Face contém cada envio de texto para imagem, inclusive LoRAs (cerca de 60 por dia em dezembro de 2026); o radar lê dela aproximadamente os últimos 8 dias, e os arquivos GGUF novos (poucos LoRAs) de várias semanas. *Recomendado, testado com 24 GB* é verde como *medido com 16 GB*, mas com contorno. Se você verificar um modelo na lista, uma janela de informações aberta dele mostra o resultado na hora.

### Atualizações

![Atualizações de modelos](images/screenshots/pt-BR/models_updates.jpg)

**Atualizações** lista os modelos instalados (com o nome que o app mostra) que têm uma versão mais nova lá de onde vieram; a aba mostra quantos.
Fica ligada por padrão (Ajustes → Privacidade) e verifica uma vez por dia, alguns segundos depois de abrir o app e
depois de cada importação (então só o modelo novo), nunca enquanto imagens são geradas ou algo é instalado; **Verificar agora** pergunta na
hora. Na primeira vez que você abre a aba, um aviso diz o que é consultado e leva ao ajuste.

- **Hugging Face**: um modelo só conta como atualizado quando um dos seus arquivos de modelo mudou no repositório: a
  importação (desde a 0.11.6) guarda a versão do repositório e os checksums dos arquivos do modelo, e a verificação os
  compara. Uma descrição alterada não é atualização. Importações antigas de arquivo único comparam o checksum que
  guardaram, a não ser que o arquivo tenha sido convertido na importação (um arquivo FP8 salvo como GGUF): o checksum
  é o do arquivo convertido. Essas importações e as importações antigas de pasta não têm o que comparar e aparecem em
  *Não verificáveis*, assim como modelos num repositório de acesso restrito que não responde sem token e páginas
  removidas.
- **Civitai**: uma versão mais nova do mesmo modelo (SafeTensor ou GGUF), também para um arquivo importado do disco
  que a busca pelo checksum associou no Civitai.

**Atualizar** importa a versão mais nova como qualquer importação (plano de memória, compressão, a regra dos 50 GB)
com o nome *Nome (data)*; o modelo antigo fica. Quando essa importação termina, essa versão deixa de ser oferecida ao modelo antigo e o VulKara pergunta se deve remover o
modelo antigo: OK o move para a Lixeira, Cancelar mantém os dois. **Ocultar** oculta essa versão; uma posterior aparece
de novo. As LoRAs têm a própria verificação na página LoRA.
