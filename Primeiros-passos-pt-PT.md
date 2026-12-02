# Primeiros passos

### Instalação

O VulKara é distribuído como DMG. Abra-o e arraste o VulKara para *Aplicações*. A app e o DMG estão assinados com um
Developer ID e notarizados pela Apple, pelo que o macOS pergunta só uma vez se deve abrir uma app transferida da
internet. Uma versão assinada, mas não notarizada, é bloqueada pelo Gatekeeper na primeira abertura noutro Mac: abra
**Definições do Sistema → Privacidade e segurança**, desloque até à mensagem sobre o VulKara e clique em **Abrir mesmo
assim** (ou clique na app no Finder com a tecla Control premida e escolha **Abrir**). Isto só é necessário uma vez.

Com o [Homebrew](https://brew.sh) também pode instalar o VulKara no Terminal: `brew install --cask revil-O/tap/vulkara`. As versões novas chegam
depois com `brew upgrade --cask vulkara`.

### O ecrã de abertura

Ao iniciar, surge uma janela com a imagem da forja: o martelo rúnico golpeia a bigorna, as faíscas transformam-se em
píxeis incandescentes e deles é forjada a valquíria. O nome junta os dois: Vulcano, o deus romano da forja, e Kára, uma
valquíria da lenda nórdica. Por baixo do nome ficam o slogan, a versão e o copyright; a imagem tem o ícone da UE
*AI GENERATED* no canto inferior direito. Entretanto, a app carrega por trás da imagem (*A preparar …*); assim que
estiver pronta e o ecrã de abertura tiver sido mostrado durante cinco segundos, este fecha-se sozinho e a app abre. Um
clique (ou ↩ ou Espaço) fecha-o mais cedo, assim que a app estiver pronta. O ecrã de abertura é uma pequena janela
própria: mesmo com *Preferir separadores: Sempre* nas definições do macOS, não abre como separador da janela principal.

### A página Início

![Página Início](images/screenshots/pt-PT/start.jpg)

A página Início mostra três passos. Cada passo recebe uma marca de verificação quando é concluído:

1. **Instalar um runtime** (Definições → Runtimes). Um runtime é o software que executa os modelos. Comece pelo
   **Diffusers (Apple GPU)**: executa a maioria dos modelos e também o importador, a deteção de pose e o filtro de
   conteúdo. O **MLX** é mais rápido para modelos FLUX e Z-Image e é o único runtime para Krea 2, Ideogram 4 e FLUX 3 Image Klein. O **ComfyUI** é opcional
   e necessário para vídeo, ampliação e modelos Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image e Fibo 2.0.
2. **Obter um modelo** (Modelos → Recomendados). Para uma primeira experiência, utilize o *SDXL 1.0* ou o *DreamShaper XL v2 Turbo*
   num Mac com 16 GB de memória, ou o *Stable Diffusion 1.5* num com 8 GB.
3. **Criar a primeira imagem** (Texto). Descreva a imagem e prima **Gerar** ou ⌘↩. O passo é marcado quando a
   primeira imagem fica pronta (ou quando o histórico já tem uma) e continua marcado mesmo depois de o histórico ser
   esvaziado.

Por baixo dos passos, a página conta os runtimes, modelos e LoRAs instalados.

O menu no canto superior direito escolhe o idioma da app (*Sistema*, English, Deutsch, Español, Português (Brasil), Português (Portugal)), a mesma
opção de **Definições → Aspeto → Idioma**.

**Requisitos do sistema:** macOS 14 (Sonoma) ou posterior em Apple silicon (M1 ou posterior), pelo menos 8 GB de memória (16 GB ou mais para
SDXL, 32 GB ou mais para os modelos FLUX grandes) e espaço livre no SSD para os runtimes (cerca de 1–1,5 GB cada) e
para os modelos (2–35 GB cada).

**Os Mac com Intel** têm uma versão própria (`VulKara-<versão>-x64.dmg`, também macOS 14 ou posterior). Calcula
SD 1.x, SD 2.x e SDXL no processador, sem GPU (SD 1.5 a 512 px: cerca de 15–17 s por passo num MacBook Pro de 2017 com
8 GB); MLX, ComfyUI, treino e modelos mais recentes como FLUX, Chroma ou Z-Image não estão disponíveis aí. O seu
PyTorch 2.2.2 é o último para Mac com Intel e tem vulnerabilidades conhecidas que já não podem ser corrigidas: por isso
a versão Intel não lê ficheiros pickle do PyTorch (`.ckpt`, `.pt`, `.pth`, `.bin`), só `.safetensors` e `.gguf`, não
executa código que venha com um modelo e recusa uma pasta de modelo que contenha ficheiros Python. Utilize modelos de
fontes em que confia.
