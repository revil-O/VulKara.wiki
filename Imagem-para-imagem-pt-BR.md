# Imagem para imagem

![Imagem para imagem](images/screenshots/pt-BR/image.jpg)

Transforma uma imagem existente numa nova: outra estação do ano, outro estilo, um esboço transformado em pintura.

- **Escolher uma imagem**: clique no campo ou solte um arquivo de imagem nele (PNG, JPEG, WebP ou BMP). O clique abre o
  seletor de imagens: seus resultados do histórico, os mais novos primeiro, com uma busca (prompt, modelo, página) e um
  filtro *Favoritos*; um clique escolhe uma imagem. **Do disco …** abre a caixa de diálogo de arquivos em vez disso.
- **Ampliar a visualização da imagem** (aqui e em Inpainting, Melhorar, Ampliar e Restaurar, também ao pintar uma
  máscara ou selecionar objetos): ⌘ + rolagem ou pinça aproxima em direção ao ponteiro, até 800 %; a rolagem então move
  a imagem, assim como arrastar com Espaço pressionado ou o botão do meio do mouse. Os pequenos controles no canto
  inferior direito (aparecem quando o ponteiro está sobre a imagem) afastam, aproximam e ajustam de novo. Pintar e
  clicar continuam funcionando com a imagem aproximada.
- **Alteração** (0,05–1): o quanto o resultado se afasta da imagem. Com 0,3 as cores e os detalhes mudam; com 0,6 o
  motivo muda enquanto a composição se mantém; acima de 0,8 resta pouco da imagem. Os modelos FLUX.2 e Qwen-Image 2.1
  não usam este controle deslizante; eles usam a imagem como referência. O Fibo 2.0 também não: ele muda a imagem como
  o prompt diz (*transforme em uma noite com neve*), e o resto fica igual. Em **Mais imagens** ele aceita até três
  imagens a mais: no prompt a imagem acima é <image_1> e estas são <image_2> a <image_4> (*vista a pessoa de <image_1>
  com o vestido de <image_2>*). Cada imagem a mais deixa os passos mais longos e usa mais memória: com quatro imagens
  um passo leva de 3,5 a 4 vezes mais que com uma (de 20 a 23 minutos por edição a 1024 px em um M2), no ComfyUI com
  cerca de 5 GB a mais de memória, no MLX com cerca de 2 GB a mais.
- **Manter a imagem (FLUX.2 [klein] 4B)**: muda só o que o prompt pede e mantém o resto: a mesma costa numa noite
  de neve, um casaco vermelho sem nenhuma outra mudança. Sem a opção, o klein pinta a imagem de novo (outra costa,
  outro fundo). Uma mudança forte de estilo fica mais leve (uma aquarela a partir de uma foto fica perto da foto). Usa
  a LoRA de consistência de lrzjason com metade da força (Apache-2.0, 0,4 GB, baixada no primeiro uso); desligada no
  início. Cerca de 0,3 GB a mais de memória; o 9B edita sem ela.
- **Prompt a partir da imagem**: escreve um prompt para a imagem escolhida: tema, cenário, luz, cores, estilo e câmera
  em um parágrafo em inglês, que você pode mudar antes de criar. Quem faz isso é o Qwen3-VL 2B (Qwen, Apache-2.0),
  neste Mac, em cerca de 15 s em um Mac mini M4; ele é baixado uma vez (4,1 GB), o modelo de imagem carregado é
  liberado para isso e o botão espera enquanto um trabalho está em andamento. Um prompt que já está no campo só é
  substituído depois de uma pergunta. As cores de uma foto em preto e branco são um palpite (chamou uma sebe cinza de
  verde-escura). Não está na interface web remota.
- O resultado tem as proporções da imagem. Para um tamanho diferente, marque **Tamanho próprio em vez das proporções da
  imagem**.
- Todos os outros ajustes funcionam como em [Texto para imagem](Texto-para-imagem-pt-BR#3-texto-para-imagem).

<table>
<tr>
<td><img src="images/lighthouse.jpg" alt="antes"><br><sub>Texto para imagem</sub></td>
<td><img src="images/lighthouse_snow.jpg" alt="depois"><br><sub>Imagem para imagem, alteração 0,6: <i>the same lighthouse in a snow storm</i></sub></td>
</tr>
</table>
