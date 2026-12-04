# Ampliar

![Ampliar](images/screenshots/pt-BR/upscale.jpg)

Amplia uma imagem 2× ou 4× e acrescenta detalhes, usando o Real-ESRGAN x4plus (64 MB, BSD-3, baixado no primeiro uso)
através do runtime ComfyUI.

- **Ampliar**: botões predefinidos ×1,5, ×2, ×2,2, ×2,5, ×3, ×3,5 e ×4, e um controle deslizante em passos de 0,1 para
  qualquer valor intermediário. O modelo sempre trabalha em 4×; um fator menor reduz o resultado depois (mais limpo do
  que ampliar normalmente).
- Uma imagem com mais de 2048 px no lado maior é primeiro reduzida a 2048; o resultado continua sendo o fator escolhido
  vezes a sua imagem, até quatro vezes a imagem reduzida (a nota do resultado avisa isso).
- A visualização grande de qualquer imagem tem um botão **Ampliar** que envia a imagem para cá.

### Melhorar: ferramentas de foto

![Melhorar](images/screenshots/pt-BR/enhance.jpg)

**Melhorar** (em Editar) trabalha numa foto com modelos pequenos neste Mac: sem prompt, sem modelo de difusão, e
cada resultado passa pela fila, pelo filtro de conteúdo e pelo histórico como qualquer outro. A lista à direita mostra
cada ferramenta com algumas palavras e onde ela roda: **GPU** (os pesos PyTorch originais via spandrel) ou **CPU** (um
modelo ONNX), numa etiqueta violeta ou verde-azulada. O selo (i) dela traz o resto: o modelo, o que ela faz em
detalhes, limites de tamanho e tamanho do download e, abaixo de uma linha, a licença, a nota dela e a fonte.

| Ferramenta | O que faz | Roda em | Tamanho · licença |
| --- | --- | --- | --- |
| **Linhas convergentes** | endireita as verticais convergentes de prédios fotografados de baixo ou de cima, sem modelo; os cantos vazios são recortados. **Intensidade** define quanto (70–90 % costuma parecer mais natural). Uma foto sem verticais claras, ou tirada quase na vertical para cima, fica como está | CPU | embutida · VulKara |
| **Horizonte** | endireita uma foto torta (horizonte, margem de água, edifícios), sem modelo. **Automático** mede a inclinação a partir das linhas longas da foto; desligado, você ajusta o **Ângulo** manualmente (±15°, passos de 0,1°). Uma foto sem horizonte claro nem verticais claras fica como está, e o resultado avisa | CPU | integrada · VulKara Um horizonte enevoado (céu cinza sobre mar cinza) muitas vezes não é encontrado: então ajuste o ângulo manualmente. |
| **Distorção da lente** | remove a distorção de barril (grande-angulares, câmeras de ação) e de almofada, também em JPEG, HEIC e PNG, sem RAW. **Automático** a mede a partir das linhas retas longas da foto; desligado, o controle **Intensidade** (de −100 a +100; 0 = nada, mais = barril, menos = almofada) a ajusta manualmente. Uma foto sem linhas retas longas fica como está; fotos olho de peixe não são para isso | CPU | integrada · VulKara |
| **Nitidez (NAFNet)** | remove o desfoque de fotos tremidas ou levemente fora de foco | CPU | 92 MB · MIT |
| **Reduzir ruído (SCUNet)** | remove o ruído de fotos reais (ISO alto, pouca luz) | GPU | 72 MB · Apache-2.0 |
| **Ampliar ×4 (SwinIR)** | amplia fotos reais quatro vezes e recria detalhes finos; uma imagem com mais de 2048 px no lado maior é primeiro reduzida a 2048 (a nota do resultado avisa isso), então os resultados chegam a no máximo 8192 px | GPU | 67 MB · Apache-2.0 |
| **Limpeza de JPEG (FBCNN)** | remove os blocos e halos de compressão JPEG forte; detecta a qualidade sozinha | GPU | 288 MB · Apache-2.0 |
| **Remover fundo (BiRefNet)** | o motivo principal sobre um fundo transparente, ou a máscara dele | CPU | 115 MB · MIT |
| **Selecionar objetos (SAM 2.1)** | clique no que deve ser selecionado (⌥ + clique no que não faz parte) | CPU | 155 MB · Apache-2.0 |

- **Bordas** (Linhas convergentes, Horizonte e Distorção da lente): ao girar ou endireitar uma foto ficam cantos vazios. **Cortar** (padrão) as corta, a foto fica um pouco menor. **Preencher** deixa o LaMa, o modelo de Restaurar, pintá-los a partir da imagem; funciona até cerca de 12 % de área vazia, com mais a foto é cortada e o resultado avisa (o mesmo se o modelo não puder ser carregado). O LaMa é baixado uma vez (0,2 GB) no primeiro uso. **Transparente** deixa os cantos vazios (um PNG com cantos transparentes); o botão **Preencher bordas com um modelo de imagem** sob o resultado abre então o [Inpainting](Inpainting-pt-BR#6-inpainting) com a imagem e os cantos vazios como máscara. Transparente é oferecido para uma só imagem, não em lote. Preencher funciona bem em céu e áreas semelhantes; em edifícios junto à borda a área preenchida pode parecer leitosa, e aí Cortar ou um modelo de imagem é melhor.
- **Automático** (Horizonte, Distorção da lente) trabalha imagem a imagem, também em lote; um ângulo ou uma intensidade ajustados manualmente valem para todas as imagens. O que foi medido está na nota do resultado (por exemplo *Horizonte nivelado em 2,3°*).

![Melhorar: Horizonte, Distorção da lente e Bordas](images/screenshots/pt-BR/enhance_geometry.jpg)

- **Baixar** busca uma ferramenta uma única vez de quem a publica, numa versão fixa e verificada (um commit do Hugging
  Face ou um arquivo de release do GitHub com seu checksum); as seis são de uso livre, também comercial. O ícone da
  lixeira move uma ferramenta instalada para a Lixeira. As ferramentas de GPU precisam do runtime Diffusers com
  spandrel: um runtime mais antigo oferece a atualização em Ajustes → Runtimes.
- **Intensidade** mistura o resultado de Nitidez, Reduzir ruído ou Ampliar com o original (100 % = só o resultado da
  ferramenta).
- **Qualidade JPEG** (Limpeza de JPEG): *Auto* deixa a ferramenta estimar o quanto a imagem foi comprimida. Botões de
  10–90 e um controle deslizante a definem manualmente: uma qualidade menor limpa com mais força (blocos, halos, mas
  também detalhes finos), uma maior com mais suavidade.
- **Caráter** (Reduzir ruído): *Natural* mantém a foto fiel; *Nítido* usa os pesos GAN do SCUNet, mais nítido, com
  textura fina inventada onde havia ruído. Nítido é baixado uma vez (72 MB) no primeiro uso.
- **Caráter** (Ampliar ×4): *Padrão* é o SwinIR; *Natural (lento)* usa o 4xBHI_dat2_real de Philip Hofmann
  (CC BY 4.0), que mantém a textura mais natural (asfalto, tijolo, folhagem), mas leva cerca de três vezes mais tempo;
  em imagens com muito ruído pode transformar o ruído numa grade fina, aí o Padrão é melhor. É baixado uma vez
  (140 MB) no primeiro uso. Num Mac mini de 16 GB uma foto de 512 px virou 2048 px em cerca de 24 s,
  incluindo o primeiro download (MEASUREMENTS 7ce).

  ![Ampliar ×4 com Natural (lento)](images/screenshots/pt-BR/enhance_natural.jpg)

- *Detalhado (IA, muito lento)* usa o SeedVR2-3B da ByteDance Seed (Apache-2.0), um modelo de difusão que roda no
  ambiente MLX: reconstrói rostos, folhagem e estruturas finas bem melhor que os outros dois, mas **inventa
  detalhes**: letras, placas de carro e estruturas pequenas podem sair diferentes da foto (o **!** ao lado de Caráter
  avisa). Não use para documentos, textos ou fotos de prova. É baixado uma vez (7,3 GB) no primeiro uso; o modelo de
  imagem carregado antes é liberado enquanto ele trabalha. Num Mac mini de 16 GB uma foto de 512 px virou 1024 px em
  cerca de 40 s e 2048 px em cerca de 2 minutos, com no máximo 11,3 GB de memória; o resultado tem no máximo 2048 px no
  lado maior (MEASUREMENTS 7cl).

  ![Ampliar ×4 com Detalhado (IA, muito lento)](images/screenshots/pt-BR/enhance_detailed.jpg)

- **Caráter** (Remover fundo): *Padrão* é o BiRefNet; *Apple Vision (rápido)* usa o detector de motivos embutido no
  macOS, o mesmo de *Selecionar motivo* no pincel de máscara: cerca de 0,2 s em vez de 5 s e quase nenhuma memória em
  vez de cerca de 9 GB, nada para baixar. Com um motivo claro os dois recortam igualmente bem (a borda do Apple Vision é
  um pouco mais suave); com várias coisas ele mantém tudo o que está em primeiro plano (um grupo inteiro, o prato ao
  lado do copo), enquanto o BiRefNet pega o mais chamativo, e numa imagem sem um motivo claro não encontra nada e
  avisa: aí escolha Padrão (MEASUREMENTS 7cm).

  ![Remover fundo com Apple Vision (rápido)](images/screenshots/pt-BR/enhance_vision.jpg)

**Várias imagens de uma vez.** *Várias imagens …* no campo de imagem vazio (ou mais de uma imagem arrastada para ele)
cria um lote: as imagens escolhidas, ou todas as imagens de uma pasta escolhida (sem subpastas), até 100, aparecem
como lista. Os ajustes à direita valem para cada uma; *Aplicar a todas* coloca um trabalho por imagem na fila, e eles
rodam um após o outro. *Cancelar o resto* tira os que ainda esperam. Uma imagem que a ferramenta não aceita (o Apple
Vision não encontra motivo) falha sozinha com a mensagem dela, as outras continuam. *Selecionar objetos* precisa de
cliques em cada imagem e por isso não funciona em lote. Num Mac mini de 16 GB, Reduzir ruído levou 66 s para 12
imagens de 1024 px.

![Um lote de imagens em Melhorar](images/screenshots/pt-BR/enhance_batch.jpg)
- **Ampliar** (ferramentas que ampliam, como Ampliar ×4): os mesmos botões predefinidos e o mesmo controle deslizante da
  página Ampliar; o resultado tem essa quantidade de vezes o tamanho da sua imagem.
- **Remover fundo**: *Transparente* gera um PNG com fundo transparente, *Máscara* a máscara em preto e branco.
- **Selecionar objetos**: cada clique refina a seleção, que aparece sobre a imagem (todo o resto escurecido).
  **Recortar** e **Salvar máscara** criam uma imagem dela; **Pintar no Inpainting** abre a página Inpainting com a
  imagem e a seleção já pintada como máscara, pronta para ser pintada de novo.
- **Importar um arquivo de modelo**: outros modelos de foto, se a licença deles permitir. Pesos PyTorch (.pth,
  .safetensors) rodam na GPU quando o spandrel conhece a arquitetura (ESRGAN, SwinIR, HAT, DAT, NAFNet, SCUNet, FBCNN,
  SPAN, OmniSR e outras; imagem colorida na entrada e na saída, ampliando 1, 2, 3, 4 ou 8 vezes); arquivos .pth são lidos
  sem executar nenhum código que possam conter. Modelos ONNX rodam na CPU e são verificados antes: uma imagem na entrada
  (1 × 3 × altura × largura), uma imagem na saída (do mesmo tamanho ou 2, 3, 4 ou 8 vezes maior) ou uma máscara, valores
  0–1 ou 0–255; modelos com operadores próprios são recusados. Imagens grandes são processadas em blocos.
- Tempos aproximados num M2 para uma foto de 768 × 768: Limpeza de JPEG 2 s, Reduzir ruído 4 s, Remover fundo 8 s,
  Nitidez 15 s, Ampliar ×4 35 s; um clique ao selecionar, alguns centésimos de segundo.
