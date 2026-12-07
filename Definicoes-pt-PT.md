# Definições

![Definições](images/screenshots/pt-PT/settings.jpg)

### Runtimes

| Runtime | Tamanho | Executa |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0,9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image e Qwen-Image 2.1, Z-Image, ficheiros GGUF e FP8, LoRAs, ControlNet; também o importador, a deteção de pose, a restauração de fotografias e o filtro de conteúdo. O Qwen-Image 2.1 precisa do diffusers 0.41: um runtime instalado antes disso avisa e recebe-o com **Atualizar** |
| **MLX** | ~1 GB | modelos FLUX e Z-Image (como repositório, texto para imagem), em geral mais rápidos e mais leves; Krea 2, Ideogram 4, FLUX 3 Image Klein e Fibo 2.0 para Macs com 16 GB; pacotes prontos em 4 bits do FLUX.2 [klein] 4B e do Z-Image Turbo (só texto para imagem); um Qwen-Image 2.1 importado pelo utilizador a partir de 36 GB (calculado, não medido) |
| **ComfyUI** | ~1,5 GB | opcional: Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image, Fibo 2.0, vídeo com Wan, ampliação |

Cada runtime é um ambiente Python separado na pasta de runtimes. **Atualizar** volta a instalá-lo com os pacotes com
que esta versão do VulKara foi testada: cada pacote numa versão fixa, por isso uma nova versão de algum deles não o
pode avariar; isto também repara um runtime que recebeu um pacote com defeito. Depois de uma atualização da app, o
VulKara faz isto sozinho no primeiro arranque, quando a nova versão traz outro conjunto. **Remover** apaga o runtime;
os modelos ficam onde estão.

#### Verificação de atualizações

Uma vez por dia (Definições → Privacidade, ativado por predefinição), alguns segundos após o arranque e nunca enquanto algo está a ser gerado ou instalado, o VulKara consulta
o pypi.org e o GitHub à procura de versões mais recentes da peça principal de cada runtime instalado: diffusers para o
Diffusers, mflux para o MLX, o próprio ComfyUI para o ComfyUI. **Verificar agora** consulta de imediato; o último
resultado fica guardado e é mostrado quando a página abre.

- *Atualização disponível: diffusers 0.41.0 → 0.42.1*: **Atualizar** instala essa versão. Um pequeno ponto no ícone
  das Definições indica que há uma.
- *Atualizado (…)*: nada a fazer.
- Uma atualização só vai até às versões com que esta versão do VulKara foi testada. Uma versão mais recente é
  mencionada (*Foi lançado o …; esta versão do VulKara usa o …*) e chega com uma atualização da app, depois de
  testada.
- *não foi possível verificar*: sem ligação, ou o servidor não respondeu; não há nada de errado com o runtime.

Não é enviado nenhum token, nem nada sobre os seus ficheiros; só são lidas as listas públicas de versões.

#### Atualizações da app

A cada 15 minutos, com a mesma definição e nunca enquanto se criam imagens (e **Verificar atualização** na página Novidades, ou **Verificar atualização…** no menu da aplicação e no da barra de menus, que abre essa página e verifica de imediato) o VulKara pergunta ao GitHub pela sua
versão mais recente. Se houver uma mais recente, um cartão no canto indica-o: **Atualizar e reiniciar** transfere-a,
verifica-a (o checksum SHA-256 que o GitHub indica para o ficheiro, a versão que contém, a assinatura Developer ID das
versões do VulKara e o Gatekeeper) e coloca-a no lugar da app quando o VulKara é encerrado; depois a nova versão
arranca. **Notas da versão** abre as notas da versão, **Mais tarde** esconde o cartão até à próxima versão.
A barra de título de cada página mostra a versão (*v0.7.9*, um clique abre Novidades) ou, com uma mais recente,
*Atualização para a versão … disponível!*: um clique traz o cartão de volta. Se algo
ainda estiver em curso (imagens, transferências, um treino, a instalação de um runtime, uma descrição de imagem ou a
exportação de um modelo), o cartão indica-o e oferece **Atualizar depois** (o VulKara atualiza e reinicia assim que
terminar; **Não esperar** anula isso; entretanto nada de novo começa) ou **Parar e atualizar agora** (pergunta antes; um runtime a ser instalado termina
primeiro). Só atualiza uma app numa pasta onde pode escrever (em Aplicações, não aberta a
partir da imagem de disco). Instalada com o Homebrew? Funciona da mesma forma; `brew upgrade --cask vulkara` também.

### Pastas

| Pasta | Predefinição | Observação |
| --- | --- | --- |
| Modelos | `~/VulKara/models` | |
| LoRAs | `~/VulKara/loras` | |
| Imagens e vídeos | `~/VulKara/images` | Os novos resultados vão para aqui; os anteriores ficam onde estão. |
| Histórico | pasta de dados da app | Uma pasta nova recebe uma cópia do histórico atual. |
| Modelos auxiliares | `~/VulKara` | ControlNets, deteção de pose e profundidade, filtro de conteúdo; transferidos quando são necessários pela primeira vez. |
| Runtimes | pasta de dados da app | Depois de uma alteração, os runtimes são reinstalados na pasta nova. |
| Cache do streaming do SSD | na pasta de cada modelo | Os blocos dos modelos carregados parte a parte do SSD (cerca do dobro do tamanho do modelo). Aqui é criada uma pasta por modelo. Num SSD interno rápido, o streaming é mais rápido do que num disco externo. |

Todas as pastas podem ficar num disco externo. **Escolher** abre a caixa de diálogo de pastas do macOS, a única forma
de definir uma pasta; **Predefinida** volta à pasta predefinida.

### Motor

- **Runtime preferido**: para modelos que tanto o Diffusers como o MLX podem executar. As opções são Automático,
  Diffusers e MLX.
- **Compressão dos modelos importados**: Quando necessário, Nunca, 8 bits ou 4 bits. Aplica-se a novas importações.
- **Memória mantida livre para outras apps**: 0 significa automático (20 %, no mínimo 4 GB).
- **Carregar modelos grandes parte a parte a partir do SSD**: *Quando necessário* (predefinição), *Sempre* ou *Nunca*. Permite
  executar modelos que não cabem na memória, a uma velocidade inferior; consulte [streaming do SSD](Modelos-pt-PT#adicionar). O local dos blocos é
  definido em Pastas → *Cache do streaming do SSD*.
- **ComfyUI: carregar modelos GGUF por partes a partir do SSD**: ligado (predefinição). O ComfyUI liberta o
  codificador de texto de um modelo depois de codificar o prompt quando sobra menos memória do que as definições
  mantêm livre. Um modelo do ComfyUI em GGUF (Wan 2.2 14B) que nem assim cabe na memória mantém só uma parte nela e lê
  o resto do ficheiro em cada passo. O Pony V7 (Q8_0, 1024 px) cabe agora em 16 GB sem o codificador de texto e é
  carregado inteiro: 47 s por passo em vez de 65 s por partes; em 24 GB 44 s (por partes demoraria 50 s). Os modelos
  que cabem não são afetados; os safetensors são sempre lidos inteiros.
- **Libertar a memória em repouso**: *Após 10 min* (predefinição), 5, 30 ou 60 min, ou *Nunca*. Sem nenhum trabalho
  durante esse tempo, os motores libertam o modelo carregado e a memória volta aos outros programas; a imagem seguinte
  volta a carregá-lo. Medido com Z-Image Turbo (MLX): depois de uma imagem os motores ocupavam 7,5 GB e, libertados,
  1,1 GB.
- **Cache de passos**: *Desativado* (predefinição), *Leve* ou *Forte*. Os passos que mal mudam a imagem reaproveitam o
  passo anterior em vez de serem calculados por completo; um modelo em streaming nem sequer lê esses blocos do SSD.
  FLUX.1 [dev] com 28 passos: *Leve* reaproveita cerca de 5 passos (cerca de 1,2× mais rápido, a imagem praticamente
  igual), *Forte* cerca de 15 (cerca de 2× mais rápido, a mesma imagem com um pouco menos de detalhes finos). Funciona
  para modelos FLUX.1 com o runtime Diffusers; a cache do diffusers não conhece os blocos do FLUX.2, do Qwen-Image 2.1
  e do Z-Image, e SD 1.x, SDXL e Chroma são calculados por completo de qualquer forma, pelo que para eles a definição
  não muda nada (o registo indica-o). Um resultado feito com passos reaproveitados indica-o na nota (quantos de
  quantos).

![Definições → Motor](images/screenshots/pt-PT/settings_engine.jpg)

As pastas e definições do motor alteradas chegam aos motores antes da tarefa seguinte: estes são reiniciados nesse
momento, pelo que o modelo seguinte é carregado novamente.

### Aspeto

**Claro ou escuro**: *Sistema* (a predefinição) segue a definição do macOS e muda com ela; *Claro* e *Escuro* mantêm a
app nesse modo. As janelas da vista grande mudam também. O ecrã de abertura fica escuro em ambos. As capturas de ecrã
deste guia mostram o modo claro.

**Idioma**: *Sistema* (a predefinição) utiliza o primeiro entre inglês, alemão, espanhol e português (Brasil, Portugal) na lista de idiomas do
macOS (Definições do Sistema → Geral → Idioma e região); se não houver nenhum, inglês. Também pode escolher um deles.
A app muda de imediato, em todas as janelas, sem reiniciar. Os nomes de modelos, LoRAs e samplers, os prompts, os
registos, o relatório de problema e as mensagens de erro dos motores continuam em inglês. Os números utilizam o
separador decimal do idioma; com *Sistema*, as datas seguem a região do macOS.

### Conteúdo

- **Permitir nudez nos resultados**: desativado por predefinição. Desativado, os resultados com nudez não são
  mostrados, e as LoRAs e imagens de pré-visualização para adultos ficam fora das listas. Independentemente desta
  definição, o conteúdo sexual que envolva menores é sempre recusado. Consulte [Regras de conteúdo](Regras-de-conteudo-pt-PT#21-regras-de-conteúdo).
- **Reproduzir um som quando a fila terminar**: ativado por predefinição. Toca quando toda a fila termina, não após
  cada tarefa.

### Acesso remoto

![Definições → Acesso remoto](images/screenshots/pt-PT/settings_remote.jpg)

Abra o VulKara num navegador noutro dispositivo na sua rede doméstica ou ligado por VPN — um telemóvel, um tablet,
outro computador — para ver o estado atual das suas imagens, introduzir e iniciar novas ideias quando estiver fora ou
ver e transferir imagens prontas no histórico. Só este Mac faz o cálculo; nada vai para a internet.

- **Permitir acesso remoto**: desativado por predefinição. Ativado, o Mac serve as páginas e a linha abaixo mostra
  *Ativo*.
- **Porta**: 8787 por predefinição. Se estiver ocupada, é usada a seguinte livre; o endereço mostra a porta que
  realmente obteve.
- **Encriptado (HTTPS)**: ativado por predefinição. O VulKara cria uma pequena autoridade de certificação própria
  deste Mac e com ela o certificado com que a interface web funciona; as ligações passam a começar por https://.
  Necessário para **Partilhar** e **Copiar imagem** no navegador, e o token deixa de atravessar a rede em texto
  simples. Desativado: HTTP simples.
- **Acessível em**: uma ligação por cada rede em que o Mac está, com o token de acesso já incluído. Abra-a no outro
  dispositivo; o token fica guardado aí, por isso é introduzido só uma vez. O ícone de copiar à direita de uma
  ligação copia-a (*Copiar ligação* enquanto o ponteiro está sobre ele), e o **código QR** abre a mesma ligação ao
  ser lido com a câmara de um telemóvel ou tablet.
- **Certificado para os seus dispositivos**: abra esta ligação uma vez em cada dispositivo e instale o certificado; a
  partir daí o navegador abre a interface web sem aviso. No iPhone ou iPad, ative-o depois em Definições → Geral →
  Informações → Definições de confiança de certificados; no Android, instale-o em Definições → Segurança →
  Encriptação e credenciais → Instalar um certificado → Certificado da AC. Até lá o navegador avisa uma vez que a
  página não é de confiança. Quando o Mac recebe outro endereço, o VulKara cria um certificado novo da mesma
  autoridade, por isso não é preciso instalar nada de novo. O certificado só é válido para endereços da sua rede
  local, nunca para outros sites.
- **Token de acesso**: uma chave aleatória criada na primeira vez que o acesso remoto é ativado. **Renovar token**
  cria uma nova de imediato — as ligações antigas deixam de funcionar e os outros dispositivos precisam da nova
  ligação.

Um navegador mostra apenas as páginas para gerar e acompanhar — Texto, Imagem, Vídeo, Ilusão, Inpainting, Pose, LoRA,
Modelos, Histórico (ver, marcar como favorito, eliminar), Favoritos, Dicas, Alterações. Em **Modelos** escolhe,
procura (*Encontrar modelos*, *Encontrar LoRAs*) e instala modelos e LoRAs de *Recomendados*, do Hugging Face e do
Civitai; adicionar ficheiros do Mac, mudar o nome, exportar e remover fica no Mac, tal como os modelos auxiliares. As
restantes páginas que pertencem ao Mac ficam lá (Definições, Treino, Melhorar, Ampliar, Restaurar, Digitalizar, Revelar, Tela, Hardware,
Registos, Licenças, Acerca de): um navegador não pode alterar definições, instalar runtimes, nem aceder a qualquer
ficheiro do Mac além das imagens que lhe são mostradas. Cada dispositivo mantém o seu próprio idioma, escolhido no navegador; o idioma do Mac
não é alterado. No navegador, **Partilhar** abre o menu de partilha do telemóvel (WhatsApp, Signal, Telegram,
Threema, Mail …) e **Copiar imagem** também fica disponível, ambos só por HTTPS; com o HTTPS desativado os botões não
aparecem.

Com o HTTPS desativado a ligação é HTTP sem cifra; use-a então só numa rede de confiança. Se o URL não puder ser
aberto no dispositivo remoto, permita ligações de entrada para o VulKara no macOS (Definições do Sistema → Rede →
Firewall).

### Privacidade

![Definições → Privacidade](images/screenshots/pt-PT/settings_privacy.jpg)

Os prompts, as imagens e os caminhos nunca saem do Mac, e os relatórios de utilização das bibliotecas (Hugging Face,
diffusers, transformers) ficam desativados.

O que o VulKara descarrega da internet, e quando: **Hugging Face** e **Civitai** quando procuras, instalas ou atualizas
um modelo, uma LoRA ou um modelo auxiliar (Civitai também para a pesquisa pelo checksum abaixo, se estiver ligada);
**GitHub** para a verificação de atualizações da app (a cada 15 minutos) e dos seus ambientes (diária) e para transferências como uv, ComfyUI
e os modelos de rosto do Restaurar; **PyPI** quando um ambiente é instalado ou atualizado. Cada um deles vê o endereço IP
do Mac e o que é descarregado; não é enviado nenhum prompt, imagem ou caminho, e o VulKara não tem telemetria.

As páginas da app só veem imagens nas pastas do próprio VulKara (imagens, modelos, LoRAs), as imagens do histórico e
as que o utilizador lhe entregou, escolhidas numa caixa de diálogo ou largadas num campo. As outras imagens do Mac
ficam fora de alcance, inclusive para código que possa ser introduzido às escondidas numa página. Uma imagem já
utilizada continua disponível; uma que nunca foi escolhida mostra a mensagem *não foi entregue à app: escolha-a
de novo*.

- **Procurar ficheiros no Civitai pelo checksum**: desativado por predefinição. Ativado, os modelos e LoRAs sem origem
  conhecida (importados do disco) são procurados no Civitai pelo SHA-256: as palavras-gatilho, uma imagem de
  pré-visualização e a licença na página Licenças. Só é enviado o checksum, mas este indica ao Civitai que ficheiros
  estão neste Mac. Desativado, indique o utilizador a página desse ficheiro na página Licenças.
- **Informações das fotografias reveladas** (sem definição): todas as informações da câmara, incluindo a localização GPS, ficam nas fotografias exportadas do Revelar. Se não devem seguir com a fotografia, remova-as antes de a partilhar. Os originais nunca são alterados.
- **Pré-visualizações de modelos e LoRAs** (sem definição): a cada arranque o VulKara obtém as pré-visualizações em falta no sítio de onde o modelo ou a LoRA veio (Civitai, ou Hugging Face: uma imagem do repositório ou do seu cartão de modelo); nenhum outro servidor é consultado, e uma fonte sem imagem não é consultada de novo. As imagens de cartões de modelo passam antes pelo filtro de conteúdo.
- **Procurar atualizações da app a cada 15 minutos e dos runtimes uma vez por dia**: ativado por predefinição; consulte
  [Verificação de atualizações](#verificação-de-atualizações). Desativado, **Verificar agora** continua a consultar quando quiser.
- **Procurar uma vez por dia versões mais recentes dos modelos instalados**: ligado por predefinição; ver
  [Atualizações](Modelos-pt-PT#atualizações). Pergunta ao Hugging Face pelo repositório e ao Civitai pelo ID de cada modelo
  instalado de lá: veem que modelos tens, nada mais é enviado (nem checksums, nem nomes de ficheiros). O token do
  Hugging Face só é enviado quando um repositório recusa o pedido sem ele.
- **Procurar uma vez por semana modelos acabados de publicar**: desligado por predefinição; ver [Radar](Modelos-pt-PT#radar). Lê as
  listas públicas do Hugging Face, do Civitai e do GitHub (mflux); nada sobre ti ou os teus modelos é enviado.
  **Verificar** num cartão pergunta ao Hugging Face por esse modelo.
- **Cache de prompts**: os prompts já codificados ficam guardados neste Mac (no máximo 2 GB, os usados há mais tempo
  saem primeiro), por isso um prompt usado de novo não precisa do codificador de texto, também depois de reiniciar
  (Diffusers e os modelos MLX que em Macs pequenos carregam o codificador de texto só para prompts novos). A linha
  mostra o tamanho; **Esvaziar** apaga a cache.

### Tokens de acesso

Tokens para o **Hugging Face** (modelos com uma licença a aceitar, como FLUX.1 dev e SD 3.5) e para o **Civitai**
(transferências que exigem uma conta). São armazenados de forma encriptada no Porta-chaves do macOS. Um token
armazenado nunca volta a ser mostrado; só pode ser substituído ou removido. Uma ligação de transferência do Civitai
copiada com `?token=…` pode ser colada sem problema: o VulKara retira o token antes de a ligação ser utilizada,
mostrada ou guardada.

Todas as definições são mantidas entre reinícios.
