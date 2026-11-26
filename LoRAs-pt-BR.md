# LoRAs

![LoRAs](images/screenshots/pt-BR/lora.jpg)

Uma LoRA é um pequeno complemento (geralmente 20–400 MB) que ensina a um modelo um estilo, um personagem ou um objeto.
A página LoRA mostra todas as LoRAs instaladas, ordenadas por família (SD 1.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, FLUX 3, Krea 2 …).
Você pode filtrá-las por família e buscar nos nomes, palavras-gatilho e categorias.

**O painel de uma LoRA:**

- **Nome**: o lápis dá à LoRA um nome próprio no app, veja [Nomes no app](Modelos-pt-BR#nomes-no-app).
- **Palavras-gatilho**: palavras que ativam a LoRA no prompt. O painel mostra de onde elas vêm (*do Civitai*, *dos
  dados de treinamento*, *editada por você*). Clique numa palavra para copiá-la; **×** a remove e **+ adicionar**
  adiciona uma.
- **Categoria**: seu próprio agrupamento, usado pela busca.
- **Da página dela**: o que os criadores da LoRA escreveram no Civitai ou no Hugging Face: descrição, tags, notas da
  versão, licença e uso comercial. É lido uma vez, guardado em cache e pode ser atualizado com o botão de seta.
- **Uma versão mais nova**: para uma LoRA do Civitai, a página avisa quando há versões mais novas para a mesma base (consulta o Civitai uma vez por sessão); **Instalar** coloca uma ao lado da LoRA, com a versão no nome.
- **Ajustes recomendados**: intensidade, passos, guidance, sampler e clip skip, conforme informados pelos criadores ou
  deduzidos das imagens de exemplo deles.
- **Prompts dos criadores**: prompts de exemplo. **Experimentar** os abre na comparação de intensidades.
- **Como usar**: um guia curto para obter bons resultados com esta LoRA.
- **Dados de treinamento**: com o que a LoRA foi treinada (resolução, imagens, épocas, passos, taxa de aprendizado) e
  as tags usadas com mais frequência. Clique numa tag para adicioná-la como palavra-gatilho.

### Comparar intensidades

![Comparar intensidades](images/screenshots/pt-BR/lora_compare.jpg)

**Comparar intensidades** (a aba no topo, ou o botão no painel de uma LoRA) gera a mesma imagem com a mesma seed em
várias intensidades da LoRA, por exemplo `0, 0.5, 1` (0 = sem a LoRA, até 8 valores entre −2 e 3). Uma **segunda
LoRA** da mesma família pode ser comparada ao mesmo tempo. **Modelo** oferece os modelos instalados compatíveis com a
LoRA; passos, guidance e tamanho são os do próprio modelo. **Inserir no prompt** adiciona as palavras-gatilho, e uma
seed vazia significa uma seed aleatória para toda a comparação. Assim se vê rapidamente qual deve ser a intensidade de
uma LoRA.

Para usar uma LoRA, adicione-a na seção **LoRAs** de uma página de geração e coloque a palavra-gatilho dela no prompt.

### A que modelo uma LoRA pertence

Uma LoRA só funciona com o tipo de modelo para o qual foi treinada. O VulKara descobre isso quando uma LoRA é
importada:

1. pela **estrutura**, os nomes e tamanhos das camadas;
2. quando as camadas deixam mais de uma opção, ou não dizem nada, pelos **metadados** (o que a ferramenta de
   treinamento gravou no arquivo);
3. depois pela **origem**: o modelo base que o Civitai indica, ou o `base_model` de um repositório do Hugging Face.

Uma LoRA sobre a qual nada disso informa é recusada com uma mensagem; ela nunca é classificada como SDXL por via das
dúvidas. Quando uma família tem modelos de tamanhos diferentes, a sub-base também é registrada: LoRAs de FLUX.2 [klein]
4B, [klein] 9B e FLUX.2 [dev] são mantidas separadas (as camadas têm outros tamanhos), assim como Wan 5B e 14B. As
páginas de geração só oferecem LoRAs compatíveis com o modelo escolhido.

Quando uma LoRA é carregada, o motor também conta quantas das camadas dela encontraram seu lugar no modelo. Abaixo de
90 %, a tarefa para com uma mensagem clara (*The LoRA … does not fit this … model: only 62 % of its layers (…) found
their place*) em vez de gerar uma imagem com a LoRA aplicada pela metade.

**Quais arquivos de LoRA carregam**: arquivos LoRA, LoCon e DoRA nos formatos dos treinadores comuns: kohya /
OneTrainer, ai-toolkit, diffusers / SimpleTuner e arquivos salvos pelo ComfyUI. Arquivos com nomes que o runtime não lê
por conta própria são convertidos ao carregar: LoRAs de FLUX.1 e Chroma com os nomes de bloco originais do ComfyUI,
dumps do peft, LoRAs de SDXL do ai-toolkit (`lora_transformer_`), arquivos com estilos de nome misturados, LoRAs de
Qwen-Image 2.1 do ai-toolkit (a camada MLP fundida é dividida em duas) e LoRAs de Z-Image com os nomes do ComfyUI ou do
kohya (a camada de atenção fundida é dividida em três; também com o runtime MLX, que igualmente recusa uma LoRA de Z-Image abaixo de 90 %). Arquivos LyCORIS **LoKr** e **LoHa** ainda não são suportados com o runtime Diffusers: uma LoRA
assim para a tarefa com *LoKr/LoHa LoRAs are not supported yet*.

LoRAs de famílias que o app ainda não consegue executar (por exemplo HiDream, Lumina 2, HunyuanVideo) aparecem nesta
página e na página Modelos sob a família delas, mas nenhuma página de geração as oferece.

Uma vez, na primeira inicialização de uma versão com detecção melhor, o VulKara verifica de novo todas as LoRAs e
modelos instalados (isso precisa do runtime Diffusers e, sem ele, espera por ele). Uma LoRA classificada na família
errada ou sem a sub-base, um checkpoint Chroma classificado como FLUX.1, ou uma LoRA de Z-Image cujo rótulo ainda diz
que nenhum modelo pode usá-la, é corrigida; cada manifesto alterado é guardado ao lado dele como
`lora.json.bak` ou `model.json.bak`. As alterações são listadas no registro.

### Incorporar LoRAs num novo modelo

**Incorporar num novo modelo …** (na página LoRA, na visão geral de uma LoRA e ao lado de *Comparar intensidades*, e
na página Treinamento quando uma LoRA está pronta) cria um modelo próprio a partir de um modelo base e uma ou mais
LoRAs com sua intensidade. O novo modelo não precisa mais de LoRA, funciona como qualquer outro modelo e aparece em
Modelos com as palavras-gatilho das LoRAs; quando é usado, essas palavras são colocadas no prompt como as LoRAs teriam
feito. O cartão dele mostra a base e as LoRAs com que foi feito. A base fica como está.

- O novo modelo é tão grande quanto a base (SD 1.5 cerca de 2 GB, SDXL cerca de 7 GB). Partes não alteradas de uma
  base diffusers (os codificadores de texto, quando nenhuma LoRA os altera) são vinculadas em vez de copiadas, onde o
  disco permite.
- A incorporação precisa de cerca do tamanho da base em memória livre; o modelo carregado é descarregado para isso, e a
  fila precisa estar vazia. Num Mac com 16 GB, SD 1.5 e SDXL cabem; FLUX.2 [klein] 4B (cerca de 10 GB) só com pouca
  coisa aberta. Um modelo que não cabe é recusado antes de qualquer carregamento, com a memória de que precisa.
- Modelos comprimidos (arquivos GGUF, FP8, NF4, Q4/Q8) não aceitam uma LoRA incorporada, nem os modelos do ComfyUI: a
  lista os mostra esmaecidos, com o motivo. Importe antes a base sem quantizar.
- Num M2, incorporar uma LoRA num SD 1.5 levou 12 s; o modelo resultante gera as mesmas imagens que a base com a LoRA
  (diferença média de 3,5 em 255, arredondamento em 16 bits).

**Exportar como um único arquivo**: o ícone de arquivo no cartão de um modelo incorporado (e de qualquer modelo SD 1.x
ou SDXL no formato de pasta) o grava como um único checkpoint `.safetensors` no formato original, onde você escolher.
Outros apps (ComfyUI, Automatic1111, Forge) o carregam como qualquer checkpoint baixado. A fila precisa estar vazia; um
modelo SDXL precisa de cerca de 7 GB de memória e de disco para isso.
