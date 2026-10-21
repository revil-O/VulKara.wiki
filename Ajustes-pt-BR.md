# Ajustes

![Ajustes](images/screenshots/pt-BR/settings.jpg)

### Runtimes

| Runtime | Tamanho | Executa |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0,9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image e Qwen-Image 2.1, Z-Image, arquivos GGUF e FP8, LoRAs, ControlNet; também o importador, a detecção de pose, a restauração de fotos e o filtro de conteúdo. O Qwen-Image 2.1 precisa do diffusers 0.41: um runtime instalado antes disso avisa e o recebe com **Atualizar** |
| **MLX** | ~1 GB | modelos FLUX e Z-Image (como repositório, texto para imagem), em geral mais rápidos e mais leves; Krea 2 e Ideogram 4 |
| **ComfyUI** | ~1,5 GB | opcional: Anima, vídeo com Wan, ampliação |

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
- **Som quando uma tarefa termina**: ativado por padrão.

### Privacidade

![Ajustes → Privacidade](images/screenshots/pt-BR/settings_privacy.jpg)

Prompts, imagens e caminhos nunca saem do Mac, e os relatórios de uso das bibliotecas (Hugging Face, diffusers,
transformers) ficam desativados.

As páginas do app só veem imagens nas pastas do próprio VulKara (imagens, modelos, LoRAs), as imagens do histórico e as
que você mesmo entregou a ele, escolhidas em um diálogo ou soltas em um campo. As outras imagens do Mac ficam fora de
alcance, inclusive para código que possa ser contrabandeado para uma página. Uma imagem já usada continua disponível;
uma que nunca foi escolhida mostra a mensagem *não foi entregue ao app: escolha-a de novo*.

- **Procurar arquivos no Civitai pelo checksum**: desativado por padrão. Ativado, modelos e LoRAs sem origem conhecida
  (importados do disco) são procurados no Civitai pelo SHA-256: as palavras-gatilho, uma imagem de prévia e a licença na
  página Licenças. Só o checksum é enviado, mas ele informa ao Civitai quais arquivos estão neste Mac. Desativado,
  indique você mesmo a página desse arquivo na página Licenças.
- **Procurar atualizações de runtimes uma vez por dia**: ativado por padrão; veja
  [Verificação de atualizações](#verificação-de-atualizações). Desativado, **Verificar agora** continua consultando quando você quiser.

### Tokens de acesso

Tokens para o **Hugging Face** (modelos com uma licença a aceitar, como FLUX.1 dev e SD 3.5) e o **Civitai**
(downloads que exigem uma conta). Eles são armazenados de forma criptografada nas Chaves do macOS. Um token armazenado
nunca é mostrado de novo; ele só pode ser substituído ou removido. Um link de download do Civitai copiado com
`?token=…` pode ser colado sem problema: o VulKara tira o token antes de o link ser usado, mostrado ou guardado.

Todos os ajustes são mantidos entre reinicializações.
