# Ampliar

![Ampliar](images/screenshots/pt-PT/upscale.jpg)

Amplia uma imagem 2× ou 4× e acrescenta detalhe, com o Real-ESRGAN x4plus (64 MB, BSD-3, transferido na primeira
utilização) através do runtime ComfyUI.

- **Ampliar**: botões predefinidos ×1,5, ×2, ×2,2, ×2,5, ×3, ×3,5 e ×4, e um nivelador em passos de 0,1 para qualquer
  valor intermédio. O modelo trabalha sempre a 4×; um fator menor reduz o resultado depois (mais limpo do que uma
  ampliação normal).
- Uma imagem com mais de 2048 px no lado maior é primeiro reduzida a 2048; o resultado continua a ser o fator escolhido
  vezes a sua imagem, até quatro vezes a imagem reduzida (a nota do resultado indica-o).
- A vista grande de qualquer imagem tem um botão **Ampliar** que envia a imagem para aqui.

### Melhorar: ferramentas de foto

![Melhorar](images/screenshots/pt-PT/enhance.jpg)

**Melhorar** (em Editar) trabalha numa fotografia com modelos pequenos neste Mac: sem prompt, sem modelo de difusão, e
cada resultado passa pela fila, pelo filtro de conteúdo e pelo histórico como qualquer outro. A lista à direita mostra
cada ferramenta com algumas palavras e onde é executada: **GPU** (os pesos PyTorch originais via spandrel) ou **CPU**
(um modelo ONNX), numa etiqueta violeta ou azul-esverdeada. O respetivo selo (i) traz o resto: o modelo, o que faz em
pormenor, limites de tamanho e tamanho da transferência e, por baixo de uma linha, a licença, a respetiva nota e a
origem.

| Ferramenta | O que faz | Executada em | Tamanho · licença |
| --- | --- | --- | --- |
| **Nitidez (NAFNet)** | remove a desfocagem de fotos tremidas ou ligeiramente desfocadas | CPU | 92 MB · MIT |
| **Reduzir ruído (SCUNet)** | remove o ruído de fotos reais (ISO elevado, pouca luz) | GPU | 72 MB · Apache-2.0 |
| **Ampliar ×4 (SwinIR)** | amplia fotos reais quatro vezes e recria detalhes finos; uma imagem com mais de 2048 px no lado maior é primeiro reduzida a 2048 (a nota do resultado indica-o), pelo que os resultados chegam no máximo a 8192 px | GPU | 67 MB · Apache-2.0 |
| **Limpeza de JPEG (FBCNN)** | remove os blocos e halos de uma compressão JPEG forte; deteta a qualidade sozinha | GPU | 288 MB · Apache-2.0 |
| **Remover fundo (BiRefNet)** | o motivo principal sobre um fundo transparente, ou a respetiva máscara | CPU | 115 MB · MIT |
| **Selecionar objetos (SAM 2.1)** | clique no que deve ser selecionado (⌥ + clique no que não faz parte) | CPU | 155 MB · Apache-2.0 |

- **Transferir** obtém uma ferramenta uma única vez de quem a publica, numa versão fixa e verificada (um commit do
  Hugging Face ou um ficheiro de release do GitHub com o respetivo checksum); as seis são de utilização livre, também
  comercial. O ícone do caixote do lixo move uma ferramenta instalada para o Lixo. As ferramentas de GPU precisam do
  runtime Diffusers com spandrel: um runtime mais antigo oferece a atualização em Definições → Runtimes.
- **Intensidade** mistura o resultado de Nitidez, Reduzir ruído ou Ampliar com o original (100 % = só o resultado da
  ferramenta).
- **Qualidade JPEG** (Limpeza de JPEG): *Auto* deixa a ferramenta estimar quanto a imagem foi comprimida. Botões de
  10–90 e um nivelador definem-na manualmente: uma qualidade mais baixa limpa com mais força (blocos, halos, mas também
  detalhes finos), uma mais alta com mais suavidade.
- **Carácter** (Reduzir ruído): *Natural* mantém a foto fiel; *Nítido* utiliza os pesos GAN do SCUNet, mais nítido, com
  textura fina inventada onde havia ruído. Nítido é transferido uma vez (72 MB) na primeira utilização.
- **Carácter** (Ampliar ×4): *Padrão* é o SwinIR; *Natural (lento)* utiliza o 4xBHI_dat2_real de Philip Hofmann
  (CC BY 4.0), que mantém a textura mais natural (asfalto, tijolo, folhagem), mas demora cerca de três vezes mais;
  em imagens com muito ruído pode transformar o ruído numa grelha fina, aí o Padrão é melhor. É transferido uma vez
  (140 MB) na primeira utilização. Num Mac mini de 16 GB uma foto de 512 px passou a 2048 px em cerca de 24 s,
  incluindo a primeira transferência (MEASUREMENTS 7ce).

  ![Ampliar ×4 com Natural (lento)](images/screenshots/pt-PT/enhance_natural.jpg)
- **Ampliar** (ferramentas que ampliam, como Ampliar ×4): os mesmos botões predefinidos e o mesmo nivelador da página
  Ampliar; o resultado tem esse número de vezes o tamanho da sua imagem.
- **Remover fundo**: *Transparente* gera um PNG com fundo transparente, *Máscara* a máscara a preto e branco.
- **Selecionar objetos**: cada clique refina a seleção, que aparece sobre a imagem (todo o resto escurecido).
  **Recortar** e **Guardar máscara** criam uma imagem a partir dela; **Pintar no Inpainting** abre a página Inpainting
  com a imagem e a seleção já pintada como máscara, pronta a ser repintada.
- **Importar um ficheiro de modelo**: outros modelos de fotografia, se a respetiva licença o permitir. Os pesos PyTorch
  (.pth, .safetensors) são executados na GPU quando o spandrel conhece a arquitetura (ESRGAN, SwinIR, HAT, DAT, NAFNet,
  SCUNet, FBCNN, SPAN, OmniSR e outras; imagem a cores na entrada e na saída, com ampliação de 1, 2, 3, 4 ou 8 vezes);
  os ficheiros .pth são lidos sem executar nenhum código que possam conter. Os modelos ONNX são executados na CPU e
  verificados antes: uma imagem na entrada (1 × 3 × altura × largura), uma imagem na saída (do mesmo tamanho ou 2, 3, 4
  ou 8 vezes maior) ou uma máscara, valores 0–1 ou 0–255; os modelos com operadores próprios são recusados. As imagens
  grandes são processadas em blocos.
- Tempos aproximados num M2 para uma foto de 768 × 768: Limpeza de JPEG 2 s, Reduzir ruído 4 s, Remover fundo 8 s,
  Nitidez 15 s, Ampliar ×4 35 s; um clique ao selecionar, algumas centésimas de segundo.
