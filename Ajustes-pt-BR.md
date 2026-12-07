# Ajustes

![Ajustes](images/screenshots/pt-BR/settings.jpg)

### Runtimes

| Runtime | Tamanho | Executa |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0,9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image e Qwen-Image 2.1, Z-Image, arquivos GGUF e FP8, LoRAs, ControlNet; também o importador, a detecção de pose, a restauração de fotos e o filtro de conteúdo. O Qwen-Image 2.1 precisa do diffusers 0.41: um runtime instalado antes disso avisa e o recebe com **Atualizar** |
| **MLX** | ~1 GB | modelos FLUX e Z-Image (como repositório, texto para imagem), em geral mais rápidos e mais leves; Krea 2, Ideogram 4, FLUX 3 Image Klein e Fibo 2.0 para Macs com 16 GB; pacotes prontos em 4 bits do FLUX.2 [klein] 4B e do Z-Image Turbo (só texto para imagem); um Qwen-Image 2.1 importado por você a partir de 36 GB (calculado, não medido) |
| **ComfyUI** | ~1,5 GB | opcional: Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image, Fibo 2.0, vídeo com Wan, ampliação |

Cada runtime é um ambiente Python separado na pasta de runtimes. **Atualizar** o instala de novo com os pacotes com
que esta versão do VulKara foi testada: cada pacote numa versão fixa, então uma nova versão de algum deles não
consegue quebrá-lo; isso também conserta um runtime que recebeu um pacote com defeito. Depois de uma atualização do
app, o VulKara faz isso sozinho no primeiro início, quando a nova versão traz outro conjunto. **Remover** apaga o
runtime; os modelos ficam onde estão.

#### Verificação de atualizações

Uma vez por dia (Ajustes → Privacidade, ativado por padrão), alguns segundos depois do início e nunca enquanto algo está sendo gerado ou instalado, o VulKara consulta
o pypi.org e o GitHub por versões mais novas da peça principal de cada runtime instalado: diffusers para o Diffusers,
mflux para o MLX, o próprio ComfyUI para o ComfyUI. **Verificar agora** consulta na hora; o último resultado fica
guardado e é mostrado quando a página abre.

- *Atualização disponível: diffusers 0.41.0 → 0.42.1*: **Atualizar** instala essa versão. Um pequeno ponto no ícone de
  Ajustes indica que há uma.
- *Atualizado (…)*: nada a fazer.
- Uma atualização só vai até as versões com que esta versão do VulKara foi testada. Uma versão mais nova é mencionada
  (*… foi lançado; esta versão do VulKara usa …*) e chega com uma atualização do app, depois de testada.
- *não foi possível verificar*: sem conexão, ou o servidor não respondeu; não há nada de errado com o runtime.

Nenhum token é enviado, nem nada sobre seus arquivos; só as listas públicas de versões são lidas.

#### Atualizações do app

A cada 15 minutos, com o mesmo ajuste e nunca enquanto imagens são criadas (e **Verificar atualização** na página Novidades, ou **Verificar atualização…** no menu do app e no da barra de menus, que abre essa página e verifica na hora) o VulKara pergunta ao GitHub pela sua
versão mais recente. Se houver uma mais nova, um cartão no canto avisa: **Atualizar e reiniciar** baixa a versão,
verifica (o checksum SHA-256 que o GitHub informa para o arquivo, a versão dentro dele, a assinatura Developer ID das
versões do VulKara e o Gatekeeper) e a coloca no lugar do app quando o VulKara é encerrado; depois a nova versão
inicia. **Notas da versão** abre as notas da versão, **Mais tarde** esconde o cartão até a próxima versão.
A barra de título de cada página mostra a versão (*v0.7.9*, um clique abre Novidades) ou, com uma mais nova,
*Atualização para a versão … disponível!*: um clique traz o cartão de volta. Se algo
ainda estiver em andamento (imagens, downloads, um treinamento, a instalação de um runtime, uma descrição de imagem ou a
exportação de um modelo), o cartão mostra e oferece **Atualizar depois** (o VulKara atualiza e reinicia assim que
terminar; **Não esperar** desfaz isso; enquanto isso nada novo começa) ou **Interromper e atualizar agora** (pergunta antes; um runtime sendo instalado
termina primeiro). Só atualiza um app numa pasta onde ele pode escrever (em Aplicativos, não aberto
pela imagem de disco). Instalado com o Homebrew? Funciona igual; `brew upgrade --cask vulkara` também.

### Pastas

| Pasta | Padrão | Observação |
| --- | --- | --- |
| Modelos | `~/VulKara/models` | |
| LoRAs | `~/VulKara/loras` | |
| Imagens e vídeos | `~/VulKara/images` | Os novos resultados vão para cá; os anteriores ficam onde estão. |
| Histórico | pasta de dados do app | Uma pasta nova recebe uma cópia do histórico atual. |
| Modelos auxiliares | `~/VulKara` | ControlNets, detecção de pose e profundidade, filtro de conteúdo; baixados quando necessários pela primeira vez. |
| Runtimes | pasta de dados do app | Depois de uma mudança, os runtimes são instalados de novo na pasta nova. |
| Cache do streaming do SSD | na pasta de cada modelo | Os blocos dos modelos carregados parte por parte do SSD (cerca de duas vezes o tamanho do modelo). Aqui é criada uma pasta por modelo. Em um SSD interno rápido, o streaming é mais rápido do que em um disco externo. |

Todas as pastas podem ficar em um disco externo. **Escolher** abre o diálogo de pastas do macOS, a única forma de
definir uma pasta; **Padrão** volta à pasta padrão.

### Motor

- **Runtime preferido**: para modelos que tanto o Diffusers quanto o MLX podem executar. As opções são Automático,
  Diffusers e MLX.
- **Compressão dos modelos importados**: Quando necessário, Nunca, 8 bits ou 4 bits. Vale para novas importações.
- **Memória mantida livre para outros apps**: 0 significa automático (20 %, no mínimo 4 GB).
- **Carregar modelos grandes parte por parte do SSD**: *Quando necessário* (padrão), *Sempre* ou *Nunca*. Permite
  executar modelos que não cabem na memória, com velocidade menor; veja [streaming do SSD](Modelos-pt-BR#adicionar). O lugar dos blocos é
  definido em Pastas → *Cache do streaming do SSD*.
- **ComfyUI: carregar modelos GGUF por partes a partir do SSD**: ligado (padrão). O ComfyUI libera o codificador de texto de
  um modelo depois de codificar o prompt quando sobra menos memória do que os ajustes mantêm livre. Um modelo do
  ComfyUI em GGUF (Wan 2.2 14B) que nem assim cabe na memória mantém só uma parte nela e lê o resto do arquivo a cada
  passo. O Pony V7 (Q8_0, 1024 px) agora cabe em 16 GB sem o codificador de texto e é carregado inteiro: 47 s por passo
  em vez de 65 s por partes; em 24 GB 44 s (por partes levaria 50 s). Modelos que cabem não são afetados; os
  safetensors são sempre lidos inteiros.
- **Liberar a memória quando ocioso**: *Após 10 min* (padrão), 5, 30 ou 60 min, ou *Nunca*. Sem nenhum trabalho por
  esse tempo, os motores liberam o modelo carregado e a memória volta para os outros programas; a próxima imagem o
  carrega de novo. Medido com Z-Image Turbo (MLX): depois de uma imagem os motores ocupavam 7,5 GB e, liberados, 1,1 GB.
- **Cache de passos**: *Desativado* (padrão), *Leve* ou *Forte*. Passos que mal mudam a imagem reaproveitam o passo
  anterior em vez de serem calculados por completo; um modelo em streaming nem lê esses blocos do SSD. FLUX.1 [dev]
  com 28 passos: *Leve* reaproveita cerca de 5 passos (cerca de 1,2× mais rápido, a imagem praticamente igual), *Forte*
  cerca de 15 (cerca de 2× mais rápido, a mesma imagem com um pouco menos de detalhes finos). Funciona para modelos
  FLUX.1 com o runtime Diffusers; o cache do diffusers não conhece os blocos do FLUX.2, do Qwen-Image 2.1 e do Z-Image,
  e SD 1.x, SDXL e Chroma são calculados por completo de qualquer forma, então para eles o ajuste não muda nada (o
  registro informa isso). Um resultado feito com passos reaproveitados informa isso na nota (quantos de quantos).

![Ajustes → Motor](images/screenshots/pt-BR/settings_engine.jpg)

Pastas e ajustes do motor alterados chegam aos motores antes da próxima tarefa: eles são reiniciados nesse momento,
então o próximo modelo é carregado de novo.

### Aparência

**Claro ou escuro**: *Sistema* (o padrão) segue o ajuste do macOS e muda junto com ele; *Claro* e *Escuro* mantêm o app
nesse modo. As janelas de visualização grande mudam junto. A tela de abertura fica escura nos dois. As capturas de tela
deste guia mostram o modo claro.

**Idioma**: *Sistema* (o padrão) usa o primeiro entre inglês, alemão, espanhol e português (Brasil, Portugal) na lista de idiomas do
macOS (Ajustes do Sistema → Geral → Idioma e Região); se não houver nenhum, inglês. Você também pode escolher um
deles. O app muda na hora, em todas as janelas, sem reiniciar. Nomes de modelos, LoRAs e samplers, prompts, os
registros, o relatório de problema e as mensagens de erro dos motores continuam em inglês. Os números usam o
separador decimal do idioma; com *Sistema*, as datas seguem a região do macOS.

### Conteúdo

- **Permitir nudez nos resultados**: desativado por padrão. Desativado, resultados com nudez não são exibidos, e LoRAs e
  imagens de prévia para adultos ficam fora das listas. Independentemente deste ajuste, conteúdo sexual envolvendo
  menores é sempre recusado. Veja [Regras de conteúdo](Regras-de-conteudo-pt-BR#21-regras-de-conteúdo).
- **Tocar um som quando a fila terminar**: ativado por padrão. Ele toca quando toda a fila termina, não após cada
  tarefa.

### Acesso remoto

![Ajustes → Acesso remoto](images/screenshots/pt-BR/settings_remote.jpg)

Abra o VulKara em um navegador em outro dispositivo na sua rede doméstica ou conectado por VPN — um celular, um
tablet, outro computador — para ver o status atual das suas imagens, digitar e iniciar novas ideias quando estiver
fora ou ver e baixar imagens prontas no histórico. Só este Mac faz o cálculo; nada vai para a internet.

- **Permitir acesso remoto**: desativado por padrão. Ativado, o Mac serve as páginas e a linha abaixo mostra *Ativo*.
- **Porta**: 8787 por padrão. Se estiver ocupada, a próxima livre é usada; o endereço mostra a porta que realmente
  obteve.
- **Criptografado (HTTPS)**: ativado por padrão. O VulKara cria uma pequena autoridade de certificação própria deste
  Mac e com ela o certificado com que a interface web funciona; os links passam a começar com https://. Necessário
  para **Compartilhar** e **Copiar imagem** no navegador, e o token não passa mais pela rede em texto claro.
  Desativado: HTTP simples.
- **Acessível em**: um link para cada rede em que o Mac está, com o token de acesso já incluído. Abra-o no outro
  dispositivo; o token fica guardado lá, então é digitado só uma vez. O ícone de copiar à direita de um link o copia
  (*Copiar link* enquanto o ponteiro está sobre ele), e o **código QR** abre o mesmo link ao ser escaneado com a
  câmera de um celular ou tablet.
- **Certificado para seus dispositivos**: abra este link uma vez em cada dispositivo e instale o certificado; a
  partir daí o navegador abre a interface web sem aviso. No iPhone ou iPad, depois ative-o em Ajustes → Geral → Sobre
  → Ajustes de Confiança de Certificados; no Android, instale-o em Configurações → Segurança → Criptografia e
  credenciais → Instalar um certificado → Certificado de CA. Até lá o navegador avisa uma vez que a página não é
  confiável. Quando o Mac recebe outro endereço, o VulKara cria um certificado novo da mesma autoridade, então nada
  precisa ser instalado de novo. O certificado só vale para endereços da sua rede local, nunca para outros sites.
- **Token de acesso**: uma chave aleatória criada na primeira vez que o acesso remoto é ativado. **Renovar token**
  cria uma nova na hora — os links antigos param de funcionar e os outros dispositivos precisam do novo link.

Um navegador mostra apenas as páginas para gerar e acompanhar — Texto, Imagem, Vídeo, Ilusão, Inpainting, Pose, LoRA,
Modelos, Histórico (ver, favoritar, excluir), Favoritos, Dicas, Mudanças. Em **Modelos** ele escolhe, busca (*Encontrar
modelos*, *Encontrar LoRAs*) e instala modelos e LoRAs de *Recomendados*, do Hugging Face e do Civitai; adicionar arquivos
do Mac, renomear, exportar e remover fica no Mac, assim como os modelos auxiliares. As demais páginas que pertencem ao
Mac ficam lá (Ajustes, Treinamento, Melhorar, Ampliar, Restaurar, Digitalizar, Revelar, Tela, Hardware, Registros, Licenças, Sobre): um
navegador não pode mudar ajustes, instalar runtimes, nem acessar nenhum arquivo do Mac além das imagens que lhe são
mostradas. Cada dispositivo mantém o próprio idioma, escolhido no navegador; o idioma do Mac não é alterado. No
navegador, **Compartilhar** abre o menu de compartilhamento do celular (WhatsApp, Signal, Telegram, Threema, Mail …)
e **Copiar imagem** também fica disponível, ambos só por HTTPS; com o HTTPS desativado os botões não aparecem.

Com o HTTPS desativado a conexão é HTTP sem criptografia; use-a então só em uma rede confiável. Se a URL não puder
ser aberta no dispositivo remoto, permita conexões de entrada para o VulKara no macOS (Ajustes do Sistema → Rede →
Firewall).

### Privacidade

![Ajustes → Privacidade](images/screenshots/pt-BR/settings_privacy.jpg)

Prompts, imagens e caminhos nunca saem do Mac, e os relatórios de uso das bibliotecas (Hugging Face, diffusers,
transformers) ficam desativados.

O que o VulKara baixa da internet, e quando: **Hugging Face** e **Civitai** quando você procura, instala ou atualiza um
modelo, uma LoRA ou um modelo auxiliar (Civitai também para a busca pelo checksum abaixo, se estiver ligada); **GitHub**
para a verificação de atualizações do app (a cada 15 minutos) e dos seus ambientes (diária) e para downloads como uv, ComfyUI e os modelos de
rosto do Restaurar; **PyPI** quando um ambiente é instalado ou atualizado. Cada um deles vê o endereço IP do Mac e o que
é baixado; nenhum prompt, imagem ou caminho é enviado, e o VulKara não tem telemetria.

As páginas do app só veem imagens nas pastas do próprio VulKara (imagens, modelos, LoRAs), as imagens do histórico e as
que você mesmo entregou a ele, escolhidas em um diálogo ou soltas em um campo. As outras imagens do Mac ficam fora de
alcance, inclusive para código que possa ser contrabandeado para uma página. Uma imagem já usada continua disponível;
uma que nunca foi escolhida mostra a mensagem *não foi entregue ao app: escolha-a de novo*.

- **Procurar arquivos no Civitai pelo checksum**: desativado por padrão. Ativado, modelos e LoRAs sem origem conhecida
  (importados do disco) são procurados no Civitai pelo SHA-256: as palavras-gatilho, uma imagem de prévia e a licença na
  página Licenças. Só o checksum é enviado, mas ele informa ao Civitai quais arquivos estão neste Mac. Desativado,
  indique você mesmo a página desse arquivo na página Licenças.
- **Informações das fotos reveladas** (sem ajuste): todas as informações da câmera, inclusive a localização GPS, ficam nas fotos exportadas do Revelar. Se não devem ir junto, remova-as antes de compartilhar a foto. Os originais nunca são alterados.
- **Pré-visualizações de modelos e LoRAs** (sem ajuste): a cada início o VulKara busca as pré-visualizações que faltam no lugar de onde o modelo ou a LoRA veio (Civitai, ou Hugging Face: uma imagem do repositório ou do seu cartão de modelo); nenhum outro servidor é consultado, e uma fonte sem imagem não é consultada de novo. Imagens de cartões de modelo passam antes pelo filtro de conteúdo.
- **Procurar atualizações do app a cada 15 minutos e dos runtimes uma vez por dia**: ativado por padrão; veja
  [Verificação de atualizações](#verificação-de-atualizações). Desativado, **Verificar agora** continua consultando quando você quiser.
- **Procurar uma vez por dia versões mais novas dos modelos instalados**: ligado por padrão; veja
  [Atualizações](Modelos-pt-BR#atualizações). Pergunta ao Hugging Face pelo repositório e ao Civitai pelo ID de cada modelo
  instalado de lá: eles veem quais modelos você tem, nada mais é enviado (nem checksums, nem nomes de arquivo). O token
  do Hugging Face só vai junto quando um repositório recusa a requisição sem ele.
- **Procurar uma vez por semana modelos recém-publicados**: desligado por padrão; veja [Radar](Modelos-pt-BR#radar). Lê as listas
  públicas do Hugging Face, do Civitai e do GitHub (mflux); nada sobre você ou seus modelos é enviado. **Verificar**
  num cartão pergunta ao Hugging Face por esse modelo.
- **Cache de prompts**: prompts já codificados ficam guardados neste Mac (no máximo 2 GB, os usados há mais tempo saem
  primeiro), então um prompt usado de novo não precisa do codificador de texto, também depois de reiniciar (Diffusers
  e os modelos MLX que em Macs pequenos carregam o codificador de texto só para prompts novos). A linha mostra o
  tamanho; **Esvaziar** apaga o cache.

### Tokens de acesso

Tokens para o **Hugging Face** (modelos com uma licença a aceitar, como FLUX.1 dev e SD 3.5) e o **Civitai**
(downloads que exigem uma conta). Eles são armazenados de forma criptografada nas Chaves do macOS. Um token armazenado
nunca é mostrado de novo; ele só pode ser substituído ou removido. Um link de download do Civitai copiado com
`?token=…` pode ser colado sem problema: o VulKara tira o token antes de o link ser usado, mostrado ou guardado.

Todos os ajustes são mantidos entre reinicializações.
