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
| **Nitidez (NAFNet)** | remove o desfoque de fotos tremidas ou levemente fora de foco | CPU | 92 MB · MIT |
| **Reduzir ruído (SCUNet)** | remove o ruído de fotos reais (ISO alto, pouca luz) | GPU | 72 MB · Apache-2.0 |
| **Ampliar ×4 (SwinIR)** | amplia fotos reais quatro vezes e recria detalhes finos; uma imagem com mais de 2048 px no lado maior é primeiro reduzida a 2048 (a nota do resultado avisa isso), então os resultados chegam a no máximo 8192 px | GPU | 67 MB · Apache-2.0 |
| **Limpeza de JPEG (FBCNN)** | remove os blocos e halos de compressão JPEG forte; detecta a qualidade sozinha | GPU | 288 MB · Apache-2.0 |
| **Remover fundo (BiRefNet)** | o motivo principal sobre um fundo transparente, ou a máscara dele | CPU | 115 MB · MIT |
| **Selecionar objetos (SAM 2.1)** | clique no que deve ser selecionado (⌥ + clique no que não faz parte) | CPU | 155 MB · Apache-2.0 |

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
