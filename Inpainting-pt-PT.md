# Inpainting

![Inpainting](images/screenshots/pt-PT/inpaint.jpg)

Repinta uma parte de uma imagem e mantém o resto.

1. Escolha a imagem.
2. **Pintar** sobre a parte que deve mudar. **Apagar** retira a pintura. **Tamanho** define o pincel (1–30 % do lado
   menor da imagem). O botão da seta desfaz o último passo, e o caixote do lixo remove toda a pintura. Uma linha fina
   branca e preta à volta do laranja mostra o limite da máscara em imagens claras e escuras.
3. Descreva o que deve aparecer na parte pintada, ou deixe o prompt vazio para apenas remover algo.
4. **Alteração** (predefinição 100 %): valores mais baixos mantêm mais do que já existe.

![Selecionar motivo](images/screenshots/pt-PT/inpaint_select.jpg)

**Selecionar motivo** encontra o motivo da imagem (uma pessoa, um animal, um objeto em primeiro plano) com o Apple
Vision neste Mac, sem descarregar nada, e adiciona-o à máscara: em menos de um segundo, alguns segundos na primeira vez
após iniciar. **Selecionar com clique** seleciona o que clica com o SAM 2.1, a ferramenta de seleção da página
Melhorar (instale-a lá primeiro): um clique adiciona, ⌥-clique retira, e a seleção é refeita com todos os cliques da
série. Ambos somam-se ao que foi pintado; **Pintar** e **Apagar** funcionam por cima como habitualmente, e o botão da
seta desfaz uma seleção ou um clique de cada vez. Uma imagem sem motivo claro (uma paisagem) mostra um aviso em vez
disso; então pinte a máscara ou selecione com clique. Ambos funcionam enquanto um trabalho corre, e nenhum está na
interface web remota.

![Vários motivos, um retirado](images/screenshots/pt-PT/inpaint_subjects.jpg)

Com **vários motivos** (garrafas, pratos, pessoas afastadas) cada um recebe o seu próprio contorno e **Selecionar
motivo** fica ligado: um clique num motivo retira-o da seleção, outro clique volta a adicioná-lo; um motivo retirado
mantém um contorno pontilhado, e o botão da seta desfaz esses cliques um de cada vez. **Pintar**, **Apagar** ou
**Selecionar com clique** terminam isso; **Selecionar motivo** volta a ligá-lo enquanto a seleção de motivos for o
último passo. Pessoas sentadas muito juntas são muitas vezes detetadas como um só motivo; então selecione uma delas
com clique. **Selecionar com clique** seleciona primeiro o objeto inteiro (a pessoa toda, não só a cara clicada); outro
clique no mesmo sítio seleciona uma parte mais pequena (o tronco, depois a cara), e mais um volta ao todo. Na página
Melhorar funciona da mesma forma.

![Remover](images/screenshots/pt-PT/inpaint_remove.jpg)

**Repintar | Remover**: **Remover** tira o objeto pintado sem prompt nem modelo de imagem; o lugar é preenchido a partir
do que o rodeia.

- **Rápido**: LaMa, cerca de um segundo na CPU; melhor para objetos pequenos sobre um fundo calmo.
- **Minucioso**: RORem, um modelo treinado para remover objetos (Apache-2.0, 6,5 GB, descarregado uma vez após uma
  pergunta). Cerca de 25 s com o carregamento e 9 GB de memória num Mac mini com 16 GB; liberta antes o modelo de imagem
  carregado. Pinta um fundo plausível em áreas grandes.
- **Auto** (predefinição): com o ObjectClear transferido, sempre **Com sombras**: em 28 imagens com edifícios e ruas, o LaMa e o RORem deixaram a sombra escura debaixo dos carros, mesmo pequenos (MEASUREMENTS 7cb). Sem ObjectClear: LaMa abaixo de 15 % da imagem, RORem acima. Sem RORem, Auto também preenche áreas grandes com
  LaMa.
- **Com sombras**: ObjectClear, um modelo treinado para remover um objeto juntamente com a sua sombra e o seu reflexo
  (7,3 GB, descarregado uma vez após uma pergunta). Pinte o objeto: uma sombra no chão ou um reflexo mais escuro que lhe
  toque desaparece com ele; pinte também um reflexo claro. Fora da parte pintada só substitui o que fica mais claro,
  como uma sombra. As pessoas que o Apple Vision encontra e que não pintou ficam como estão (até quatro, sobretudo as da frente). Uma pessoa mesmo ao lado do objeto ainda pode ficar desfocada: o ObjectClear pinta a margem suave da parte pintada a partir da sua própria imagem mais pequena; use Minucioso ou Comparar aí. De vez em quando, sobretudo com a parte pintada de forma grosseira, o ObjectClear volta a pintar o objeto em vez de o remover; o VulKara deteta isso e preenche a parte de novo como o Auto sem ObjectClear (a nota do trabalho indica-o). Os rostos de outras pessoas ficam como estão quando o detetor de rostos de Restaurar está
  transferido e os encontra; um rosto cujos olhos, nariz ou boca pinte conta como pintado. Cerca de 1–1,5 min por imagem com o carregamento e cerca de 8 GB de memória num Mac mini com
  16 GB; liberta antes o modelo de imagem carregado. Use-o quando com os outros métodos fica uma mancha escura ou um
  reflexo; em imagens sem sombra não traz nada a mais do que o Minucioso. A sua licença (S-Lab License 1.0) só permite
  uso não comercial.
- **Comparar**: uma imagem com cada método deste Mac (Rápido, e Minucioso e Com sombras quando transferidos), lado a
  lado nos resultados, para ficar com a melhor. Todos os métodos inventam algo de vez em quando, mais em áreas
  grandes: uma mesa que continua onde acabava, um objeto que nunca existiu. Remover um objeto de cada vez também
  ajuda. Depois de Comparar não aparece Remover outra vez: abra a imagem que fica e continue a partir dela.

A parte pintada é ampliada em 1,5 % do lado maior da imagem, as suas cores são ajustadas ao que a rodeia e é misturada
suavemente; fora dela a imagem fica como está. A sombra do objeto só desaparece se também for pintada, ou com **Com
sombras**. **Remover outra vez** remove mais uma vez no último resultado com a mesma máscara, para restos. Na interface
web remota, o RORem e o ObjectClear só podem ser descarregados no Mac.

Os modelos que fazem inpainting são SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] e
Fibo 2.0. O *SDXL Inpainting* (nos modelos recomendados) é treinado para isso e integra o novo de forma limpa, cerca de
1½ minuto por imagem num Mac mini com 16 GB; o FLUX.2 [klein] 4B demora cerca de 2 minutos e pinta mais pormenores; o *FLUX.1 Fill [dev]* (também recomendado, precisa de um token do Hugging Face) integra melhor, cerca de 13–14 minutos. Com o FLUX.1 [dev] ou [schnell] a página avisa que pode ficar um contorno ténue da parte pintada. Com
o prompt vazio a parte pintada é removida: o LaMa preenche-a primeiro a partir do que a rodeia e o modelo só a refina
(**Alteração** no máximo 40 %), assim nada de novo é inventado ali. O Fibo 2.0 repinta a parte pintada como o prompt diz (*uma pequena cabana
vermelha*) e não usa **Alteração**; fora da máscara a imagem fica igual, píxel a píxel.
