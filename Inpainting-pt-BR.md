# Inpainting

![Inpainting](images/screenshots/pt-BR/inpaint.jpg)

Repinta uma parte de uma imagem e mantém o resto.

1. Escolha a imagem.
2. **Pintar** sobre a parte que deve mudar. **Apagar** retira a pintura. **Tamanho** define o pincel (1–30 % do lado
   menor da imagem). O botão de seta desfaz a última etapa, e a lixeira remove toda a pintura. Uma linha fina branca e
   preta em volta do laranja mostra a borda da máscara em imagens claras e escuras.
3. Descreva o que deve aparecer na parte pintada, ou deixe o prompt vazio para apenas remover algo.
4. **Alteração** (padrão 100 %): valores menores mantêm mais do que já existe.

![Selecionar motivo](images/screenshots/pt-BR/inpaint_select.jpg)

**Selecionar motivo** encontra o motivo da imagem (uma pessoa, um animal, um objeto em primeiro plano) com o Apple
Vision neste Mac, sem download, e o adiciona à máscara: em menos de um segundo, alguns segundos na primeira vez após
iniciar. **Selecionar com clique** seleciona o que você clica com o SAM 2.1, a ferramenta de seleção da página
Melhorar (instale-a lá primeiro): um clique adiciona, ⌥-clique retira, e a seleção é refeita com todos os cliques da
série. Ambos se somam ao que foi pintado; **Pintar** e **Apagar** funcionam por cima como de costume, e o botão de seta
desfaz uma seleção ou um clique de cada vez. Uma imagem sem motivo claro (uma paisagem) mostra um aviso no lugar;
então pinte a máscara ou selecione com clique. Ambos funcionam enquanto um trabalho roda, e nenhum está na interface
web remota.

![Vários motivos, um retirado](images/screenshots/pt-BR/inpaint_subjects.jpg)

Com **vários motivos** (garrafas, pratos, pessoas afastadas) cada um ganha o seu próprio contorno e **Selecionar
motivo** fica ligado: um clique em um motivo o retira da seleção, outro clique o adiciona de volta; um motivo retirado
mantém um contorno pontilhado, e o botão de seta desfaz esses cliques um de cada vez. **Pintar**, **Apagar** ou
**Selecionar com clique** encerram isso; **Selecionar motivo** liga de novo enquanto a seleção de motivos for o último
passo. Pessoas sentadas muito próximas costumam ser detectadas como um só motivo; então selecione uma delas com
clique. **Selecionar com clique** pega primeiro o objeto inteiro (a pessoa toda, não só o rosto clicado); outro clique
no mesmo ponto pega uma parte menor (o tronco, depois o rosto), e mais um volta ao todo. Na página Melhorar funciona
do mesmo jeito.

![Remover](images/screenshots/pt-BR/inpaint_remove.jpg)

**Repintar | Remover**: **Remover** tira o objeto pintado sem prompt nem modelo de imagem; o lugar é preenchido a partir
do entorno.

- **Rápido**: LaMa, cerca de um segundo na CPU; melhor para objetos pequenos sobre um fundo calmo.
- **Minucioso**: RORem, um modelo treinado para remover objetos (Apache-2.0, 6,5 GB, baixado uma vez após uma pergunta).
  Cerca de 25 s com o carregamento e 9 GB de memória em um Mac mini com 16 GB; ele libera antes o modelo de imagem
  carregado. Pinta um fundo plausível em áreas grandes.
- **Auto** (padrão): com o ObjectClear baixado, sempre **Com sombras**: em 28 imagens com prédios e ruas, o LaMa e o RORem deixaram a sombra escura sob os carros, mesmo pequenos (MEASUREMENTS 7cb). Sem ObjectClear: LaMa abaixo de 15 % da imagem, RORem acima. Sem RORem, Auto também preenche áreas grandes com LaMa.
- **Com sombras**: ObjectClear, um modelo treinado para remover um objeto junto com a sombra e o reflexo dele (7,3 GB,
  baixado uma vez após uma pergunta). Pinte o objeto: uma sombra no chão ou um reflexo mais escuro que encoste nele some
  junto; pinte também um reflexo claro. Fora da parte pintada ele só substitui o que fica mais claro, como uma sombra.
  Pessoas que o Apple Vision encontra e que você não pintou ficam como estão (até quatro, sobretudo as da frente). Uma pessoa logo ao lado do objeto ainda pode ficar borrada: o ObjectClear pinta a borda suave da parte pintada a partir da sua própria imagem menor; use Minucioso ou Comparar ali. De vez em quando, sobretudo com a parte pintada de forma grosseira, o ObjectClear pinta o objeto de novo em vez de removê-lo; o VulKara percebe isso e preenche a parte de novo como o Auto sem ObjectClear (a nota do trabalho informa). Rostos de outras pessoas ficam como estão quando o detector de rostos de Restaurar está baixado e os encontra; um
  rosto cujos olhos, nariz ou boca você pinta conta como pintado. Cerca de 1–1,5 min por imagem com o carregamento e cerca de 8 GB de memória em um Mac mini com 16 GB; ele libera
  antes o modelo de imagem carregado. Use-o quando com os outros métodos fica uma mancha escura ou um reflexo; em
  imagens sem sombra ele não traz nada a mais que o Minucioso. A licença dele (S-Lab License 1.0) só permite uso não
  comercial.
- **Comparar**: uma imagem com cada método deste Mac (Rápido, e Minucioso e Com sombras quando baixados), lado a lado
  nos resultados, para ficar com a melhor. Todo método inventa algo de vez em quando, mais em áreas grandes: uma mesa
  que continua onde terminava, um objeto que nunca existiu. Remover um objeto de cada vez também ajuda. Depois de
  Comparar não aparece Remover de novo: abra a imagem que você vai manter e continue a partir dela.

A parte pintada é ampliada em 1,5 % do lado maior da imagem, suas cores são ajustadas ao entorno e ela é mesclada
suavemente; fora dela a imagem fica como está. A sombra do objeto só some se também for pintada, ou com **Com sombras**.
**Remover de novo** remove mais uma vez no último resultado com a mesma máscara, para restos. Na interface web remota,
RORem e ObjectClear só podem ser baixados no Mac.

Os modelos que fazem inpainting são SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] e
Fibo 2.0. O *SDXL Inpainting* (nos modelos recomendados) é treinado para isso e integra o novo de forma limpa, cerca de
1½ minuto por imagem em um Mac mini com 16 GB; o FLUX.2 [klein] 4B leva cerca de 2 minutos e pinta mais detalhes; o *FLUX.1 Fill [dev]* (também recomendado, precisa de um token do Hugging Face) integra melhor, cerca de 13–14 minutos. Com o FLUX.1 [dev] ou [schnell] a página avisa que pode ficar um contorno fraco da parte pintada. Com o
prompt vazio a parte pintada é removida: o LaMa a preenche primeiro a partir do entorno e o modelo só a refina
(**Alteração** no máximo 40 %), assim nada novo é inventado ali. O Fibo 2.0 repinta a parte pintada como o prompt diz (*uma pequena cabana
vermelha*) e não usa **Alteração**; fora da máscara a imagem fica igual, pixel por pixel.
