# Primeiros passos

### Instalação

O VulKara vem como DMG. Abra-o e arraste o VulKara para *Aplicativos*. O app e o DMG são assinados com um Developer ID
e notarizados pela Apple, então o macOS pergunta só uma vez se deve abrir um app baixado da internet. Uma versão
assinada, mas não notarizada, é bloqueada pelo Gatekeeper na primeira abertura em outro Mac: abra **Ajustes do Sistema →
Privacidade e Segurança**, role até a mensagem sobre o VulKara e clique em **Abrir Mesmo Assim** (ou clique com a tecla
Control pressionada no app no Finder e escolha **Abrir**). Isso só é necessário uma vez.

Com o [Homebrew](https://brew.sh) também dá para instalar o VulKara pelo Terminal: `brew install --cask revil-O/tap/vulkara`. As versões novas vêm
depois com `brew upgrade --cask vulkara`.

### A tela de abertura

Ao iniciar, aparece uma janela com a imagem da forja: o martelo rúnico golpeia a bigorna, as faíscas viram pixels
incandescentes e deles é forjada a valquíria. O nome une os dois: Vulcano, o deus romano da forja, e Kára, uma
valquíria da lenda nórdica. Abaixo do nome ficam o slogan, a versão e o copyright; a imagem leva o ícone da UE
*AI GENERATED* no canto inferior direito. Enquanto isso, o app carrega por trás da imagem (*Preparando …*); assim que
ele está pronto e a tela de abertura já foi exibida por cinco segundos, ela se fecha sozinha e o app abre. Um clique
(ou ↩ ou Espaço) a fecha antes, assim que o app estiver pronto. A tela de abertura é uma pequena janela própria: mesmo
com *Preferir abas: Sempre* nos ajustes do macOS, ela não abre como aba da janela principal.

### A página Início

![Página Início](images/screenshots/pt-BR/start.jpg)

A página Início mostra três passos. Cada passo recebe uma marca de verificação quando é concluído:

1. **Instalar um runtime** (Ajustes → Runtimes). Um runtime é o software que executa os modelos. Comece com
   **Diffusers (Apple GPU)**: ele executa a maioria dos modelos e também o importador, a detecção de pose e o filtro de
   conteúdo. O **MLX** é mais rápido para modelos FLUX e Z-Image e é o único runtime para Krea 2, Ideogram 4 e FLUX 3 Image Klein. O **ComfyUI** é opcional
   e necessário para vídeo, ampliação e modelos Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image e Fibo 2.0.
2. **Obter um modelo** (Modelos → Recomendados). Para uma primeira tentativa, use *SDXL 1.0* ou *DreamShaper XL v2 Turbo*
   num Mac com 16 GB de memória, ou *Stable Diffusion 1.5* num com 8 GB.
3. **Criar sua primeira imagem** (Texto). Descreva a imagem e pressione **Gerar** ou ⌘↩. O passo é marcado quando a
   primeira imagem fica pronta (ou quando o histórico já tem uma) e continua marcado mesmo depois de o histórico ser
   esvaziado.

Abaixo dos passos, a página conta os runtimes, modelos e LoRAs instalados.

O menu no canto superior direito escolhe o idioma do app (*Sistema*, English, Deutsch, Español, Português (Brasil),
Português (Portugal)), a mesma
opção de **Ajustes → Aparência → Idioma**.

**Requisitos do sistema:** macOS 14 (Sonoma) ou mais novo em Apple silicon (M1 ou mais novo), pelo menos 8 GB de memória (16 GB ou mais para
SDXL, 32 GB ou mais para os modelos FLUX grandes) e espaço livre no SSD para os runtimes (cerca de 1–1,5 GB cada) e para
os modelos (2–35 GB cada).

**Macs com Intel** têm uma versão própria (`VulKara-<versão>-x64.dmg`, também macOS 14 ou mais novo). Ela calcula
SD 1.x, SD 2.x e SDXL no processador, sem GPU (SD 1.5 a 512 px: cerca de 15–17 s por passo num MacBook Pro de 2017 com
8 GB); MLX, ComfyUI, treinamento e modelos mais novos como FLUX, Chroma ou Z-Image não estão disponíveis ali. O seu
PyTorch 2.2.2 é o último para Macs com Intel e tem vulnerabilidades conhecidas que não podem mais ser corrigidas: por
isso a versão Intel não lê arquivos pickle do PyTorch (`.ckpt`, `.pt`, `.pth`, `.bin`), só `.safetensors` e `.gguf`,
não executa código que venha com um modelo e recusa uma pasta de modelo que contenha arquivos Python. Use modelos de
fontes em que você confia.
