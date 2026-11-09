# Imagem para imagem

![Imagem para imagem](images/screenshots/pt-PT/image.jpg)

Transforma uma imagem existente numa nova: outra estação do ano, outro estilo, um esboço transformado em pintura.

- **Escolher uma imagem**: clique no campo ou largue nele um ficheiro de imagem (PNG, JPEG, WebP ou BMP). O clique abre
  o seletor de imagens: os seus resultados do histórico, os mais recentes primeiro, com uma pesquisa (prompt, modelo,
  página) e um filtro *Favoritos*; um clique escolhe uma imagem. **Do disco …** abre antes a caixa de diálogo de
  ficheiros.
- **Ampliar a vista da imagem** (aqui e em Inpainting, Melhorar, Ampliar e Restaurar, também ao pintar uma máscara ou
  ao selecionar objetos): ⌘ + deslocar ou juntar/afastar os dedos aproxima em direção ao cursor, até 800 %; deslocar
  passa então a mover a imagem, tal como arrastar com Espaço premido ou o botão do meio do rato. Os pequenos controlos
  no canto inferior direito (aparecem quando o cursor está sobre a imagem) afastam, aproximam e voltam a ajustar.
  Pintar e clicar continuam a funcionar com a imagem ampliada.
- **Alteração** (0,05–1): quanto o resultado se afasta da imagem. Com 0,3 mudam as cores e os detalhes; com 0,6 muda o
  motivo, mas a composição mantém-se; acima de 0,8 resta pouco da imagem. Os modelos FLUX.2 e Qwen-Image 2.1 não
  utilizam este nivelador; utilizam a imagem como referência. O Fibo 2.0 também não: muda a imagem como o prompt diz
  (*transforma-a numa noite com neve*), e o resto fica igual. Em **Mais imagens** aceita até três imagens a mais: no
  prompt a imagem acima é <image_1> e estas são <image_2> a <image_4> (*veste a pessoa de <image_1> com o vestido de
  <image_2>*). Cada imagem a mais torna os passos mais longos e usa mais memória: com quatro imagens um passo demora
  de 3,5 a 4 vezes mais do que com uma (de 20 a 23 minutos por edição a 1024 px num M2), no ComfyUI com cerca de 5 GB
  a mais de memória, no MLX com cerca de 2 GB a mais.
- **Manter a imagem (FLUX.2 [klein] 4B)**: muda só o que o prompt pede e mantém o resto: a mesma costa numa noite
  de neve, um casaco vermelho sem mais nenhuma alteração. Sem a opção, o klein pinta a imagem de novo (outra costa,
  outro fundo). Uma mudança forte de estilo fica mais leve (uma aguarela a partir de uma fotografia fica perto da
  fotografia). Utiliza a LoRA de consistência de lrzjason com metade da força (Apache-2.0, 0,4 GB, transferida na
  primeira utilização); desligada no início. Cerca de 0,3 GB a mais de memória; o 9B edita sem ela.
- **Prompt a partir da imagem**: escreve um prompt para a imagem escolhida: tema, cenário, luz, cores, estilo e câmara
  num parágrafo em inglês, que pode alterar antes de criar. Quem o faz é o Qwen3-VL 2B (Qwen, Apache-2.0), neste Mac,
  em cerca de 15 s num Mac mini M4; é transferido uma vez (4,1 GB), o modelo de imagem carregado é libertado para isso
  e o botão espera enquanto decorre um trabalho. Um prompt que já está no campo só é substituído depois de uma
  pergunta. As cores de uma fotografia a preto e branco são uma suposição (chamou verde-escura a uma sebe cinzenta).
  Não está na interface web remota.
- O resultado tem as proporções da imagem. Para um tamanho diferente, assinale **Tamanho personalizado em vez das
  proporções da imagem**.
- Todas as outras definições funcionam como em [Texto para imagem](Texto-para-imagem-pt-PT#3-texto-para-imagem).

<table>
<tr>
<td><img src="images/lighthouse.jpg" alt="antes"><br><sub>Texto para imagem</sub></td>
<td><img src="images/lighthouse_snow.jpg" alt="depois"><br><sub>Imagem para imagem, alteração 0,6: <i>the same lighthouse in a snow storm</i></sub></td>
</tr>
</table>
