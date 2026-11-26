# LoRAs

![LoRAs](images/screenshots/pt-PT/lora.jpg)

Uma LoRA é um pequeno complemento (normalmente 20–400 MB) que ensina a um modelo um estilo, uma personagem ou um
objeto. A página LoRA mostra todas as LoRAs instaladas, ordenadas por família (SD 1.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, FLUX 3, Krea 2 …).
Pode filtrá-las por família e pesquisar nos nomes, palavras-gatilho e categorias.

**O painel de uma LoRA:**

- **Nome**: o lápis dá à LoRA um nome próprio na app, consulte [Nomes na app](Modelos-pt-PT#nomes-na-app).
- **Palavras-gatilho**: palavras que ativam a LoRA no prompt. O painel mostra de onde vêm (*do Civitai*, *dos dados de
  treino*, *editada por si*). Clique numa palavra para a copiar; **×** remove-a e **+ adicionar** acrescenta uma.
- **Categoria**: o seu próprio agrupamento, utilizado pela pesquisa.
- **Da página dela**: o que os criadores da LoRA escreveram no Civitai ou no Hugging Face: descrição, etiquetas, notas
  da versão, licença e uso comercial. É lido uma vez, guardado em cache e pode ser atualizado com o botão da seta.
- **Uma versão mais recente**: para uma LoRA do Civitai, a página indica quando há versões mais recentes para a mesma base (consulta o Civitai uma vez por sessão); **Instalar** coloca uma ao lado da LoRA, com a versão no nome.
- **Definições recomendadas**: intensidade, passos, guidance, sampler e clip skip, conforme indicados pelos criadores
  ou deduzidos das respetivas imagens de exemplo.
- **Prompts dos criadores**: prompts de exemplo. **Experimentar** abre-os na comparação de intensidades.
- **Como usar**: um guia curto para obter bons resultados com esta LoRA.
- **Dados de treino**: com o que a LoRA foi treinada (resolução, imagens, épocas, passos, taxa de aprendizagem) e as
  etiquetas mais utilizadas. Clique numa etiqueta para a adicionar como palavra-gatilho.

### Comparar intensidades

![Comparar intensidades](images/screenshots/pt-PT/lora_compare.jpg)

**Comparar intensidades** (o separador no topo, ou o botão no painel de uma LoRA) gera a mesma imagem com a mesma seed
em várias intensidades da LoRA, por exemplo `0, 0.5, 1` (0 = sem a LoRA, até 8 valores entre −2 e 3). Uma **segunda
LoRA** da mesma família pode ser comparada ao mesmo tempo. **Modelo** oferece os modelos instalados compatíveis com a
LoRA; passos, guidance e tamanho são os do próprio modelo. **Inserir no prompt** acrescenta as palavras-gatilho, e uma
seed vazia significa uma seed aleatória para toda a comparação. Assim vê-se rapidamente qual deve ser a intensidade de
uma LoRA.

Para usar uma LoRA, adicione-a na secção **LoRAs** de uma página de geração e coloque a respetiva palavra-gatilho no
prompt.

### A que modelo pertence uma LoRA

Uma LoRA só funciona com o tipo de modelo para o qual foi treinada. O VulKara descobre-o quando uma LoRA é importada:

1. pela **estrutura**, os nomes e tamanhos das camadas;
2. quando as camadas deixam mais de uma opção, ou não dizem nada, pelos **metadados** (o que a ferramenta de
   treino gravou no ficheiro);
3. depois pela **origem**: o modelo base que o Civitai indica, ou o `base_model` de um repositório do Hugging Face.

Uma LoRA sobre a qual nada disto informa é recusada com uma mensagem; nunca é classificada como SDXL só por precaução.
Quando uma família tem modelos de tamanhos diferentes, a sub-base também é registada: as LoRAs de FLUX.2 [klein]
4B, [klein] 9B e FLUX.2 [dev] são mantidas separadas (as camadas têm outros tamanhos), tal como Wan 5B e 14B. As
páginas de geração só oferecem LoRAs compatíveis com o modelo escolhido.

Quando uma LoRA é carregada, o motor conta também quantas das suas camadas encontraram o seu lugar no modelo. Abaixo
de 90 %, a tarefa para com uma mensagem clara (*The LoRA … does not fit this … model: only 62 % of its layers (…) found
their place*) em vez de gerar uma imagem com a LoRA aplicada a meio.

**Que ficheiros de LoRA carregam**: ficheiros LoRA, LoCon e DoRA nos formatos dos treinadores comuns: kohya /
OneTrainer, ai-toolkit, diffusers / SimpleTuner e ficheiros guardados pelo ComfyUI. Os ficheiros com nomes que o
runtime não lê por si são convertidos ao carregar: LoRAs de FLUX.1 e Chroma com os nomes de bloco originais do ComfyUI,
dumps do peft, LoRAs de SDXL do ai-toolkit (`lora_transformer_`), ficheiros com estilos de nome misturados, LoRAs de
Qwen-Image 2.1 do ai-toolkit (a camada MLP fundida é dividida em duas) e LoRAs de Z-Image com os nomes do ComfyUI ou do
kohya (a camada de atenção fundida é dividida em três; também com o runtime MLX, que igualmente recusa uma LoRA de Z-Image abaixo de 90 %). Os ficheiros LyCORIS **LoKr** e **LoHa** ainda não são suportados com o runtime Diffusers: uma LoRA
destas para a tarefa com *LoKr/LoHa LoRAs are not supported yet*.

As LoRAs de famílias que a app ainda não consegue executar (por exemplo HiDream, Lumina 2, HunyuanVideo) aparecem
nesta página e na página Modelos sob a respetiva família, mas nenhuma página de geração as oferece.

Uma vez, no primeiro arranque de uma versão com melhor deteção, o VulKara volta a verificar todas as LoRAs e modelos
instalados (isto precisa do runtime Diffusers e, sem ele, fica à espera dele). Uma LoRA classificada na família errada
ou sem a sub-base, um checkpoint Chroma classificado como FLUX.1, ou uma LoRA de Z-Image cuja etiqueta ainda diz que
nenhum modelo a pode usar, é corrigida; cada manifesto alterado é guardado ao lado como
`lora.json.bak` ou `model.json.bak`. As alterações são listadas no registo.

### Incorporar LoRAs num novo modelo

**Incorporar num novo modelo …** (na página LoRA, na vista geral de uma LoRA e ao lado de *Comparar intensidades*, e
na página Treino quando uma LoRA está pronta) cria um modelo próprio a partir de um modelo base e de uma ou mais LoRAs
com a respetiva intensidade. O novo modelo já não precisa de LoRA, funciona como qualquer outro modelo e aparece em
Modelos com as palavras-gatilho das LoRAs; quando é utilizado, essas palavras são colocadas no prompt tal como as LoRAs
teriam feito. O respetivo cartão mostra a base e as LoRAs com que foi feito. A base fica como está.

- O novo modelo é tão grande como a base (SD 1.5 cerca de 2 GB, SDXL cerca de 7 GB). As partes não alteradas de uma
  base diffusers (os codificadores de texto, quando nenhuma LoRA os altera) são ligadas em vez de copiadas, onde o
  disco o permite.
- A incorporação precisa de cerca do tamanho da base em memória livre; o modelo carregado é descarregado para isso, e a
  fila tem de estar vazia. Num Mac com 16 GB, SD 1.5 e SDXL cabem; FLUX.2 [klein] 4B (cerca de 10 GB) só com pouca
  coisa aberta. Um modelo que não cabe é recusado antes de qualquer carregamento, com a memória de que precisa.
- Os modelos comprimidos (ficheiros GGUF, FP8, NF4, Q4/Q8) não aceitam uma LoRA incorporada, nem os modelos do
  ComfyUI: a lista mostra-os esbatidos, com o motivo. Importe antes a base sem quantizar.
- Num M2, incorporar uma LoRA num SD 1.5 demorou 12 s; o modelo resultante gera as mesmas imagens que a base com a LoRA
  (diferença média de 3,5 em 255, arredondamento em 16 bits).

**Exportar como um único ficheiro**: o ícone de ficheiro no cartão de um modelo incorporado (e de qualquer modelo SD
1.x ou SDXL no formato de pasta) grava-o como um único checkpoint `.safetensors` no formato original, onde escolher.
Outras apps (ComfyUI, Automatic1111, Forge) carregam-no como qualquer checkpoint transferido. A fila tem de estar
vazia; um modelo SDXL precisa de cerca de 7 GB de memória e de disco para isso.
