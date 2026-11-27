# Restaurar

![Restaurar](images/screenshots/pt-PT/restore.jpg)

![Uma foto feita por IA, envelhecida e restaurada pelo VulKara: pó e riscos removidos, detalhes reparados, o rosto restaurado](images/restore_example.jpg)

**Várias imagens de uma vez** também funciona aqui, como em Melhorar: cada imagem é restaurada inteira com as etapas e
a nota escolhidas (uma máscara pintada e a pré-visualização pertencem a uma imagem e ficam de fora; os rostos são
procurados em cada imagem). O modelo de IA é carregado uma vez para o lote inteiro: num Mac mini de 16 GB seis imagens
com *Danos graves* demoraram 153 s a primeira e cerca de 120 s cada uma das outras.

![Um lote de imagens em Restaurar](images/screenshots/pt-PT/restore_batch.jpg)

Restaura fotografias antigas: dominantes de cor, cores desbotadas, imagens e rostos suaves e desfocados, riscos,
vincos, manchas, furos e preto e branco. Escolha a foto (ou largue-a sobre o campo) e prima **Restaurar** ou ⌘↩. Uma
foto a preto e branco ou virada é reconhecida e fica com *Colorir uma foto a preto e branco* ativado.

Uma foto com perfil de cor (Display P3, Adobe RGB ou HDR, como *Rec. 2020 PQ*, que algumas apps de ampliação e iPhones
gravam) é primeiro convertida para sRGB; lida sem o perfil, ficaria sem vida e acinzentada. Isto aplica-se a todas as
páginas que recebem uma imagem.

**Etapas** (qualquer combinação):

| Etapa | Como |
| --- | --- |
| **Corrigir dominante de cor e contraste** | Sem modelo: equilíbrio de brancos (uma dominante vermelha ou amarela é neutralizada; uma foto a preto e branco virada fica cinzento neutro), níveis e contraste local apenas no brilho. Os tons claros são comprimidos em vez de cortados, pelo que um vestido branco mantém as pregas. **Intensidade** 20–100 % (predefinição 80 %). |
| **Reparar danos (IA)** | Um modelo FLUX.2 edita a foto (Modelos → Recomendados: FLUX.2 [klein]). **Passos do modelo** 2–12. Sem pintura, repinta a foto inteira: roupas, folhas e fundos suaves ganham detalhes reais, mas os rostos podem transformar-se nos de outras pessoas; por isso, os rostos são retirados da foto antes do reparo quando *Restaurar rostos* está ativado. **LoRA de consistência (FLUX.2 [klein] 4B)**, ligada por predefinição: a LoRA de lrzjason (Apache-2.0, 0,4 GB, transferida uma vez) mantém a reparação mais próxima da fotografia e os riscos desaparecem melhor; precisa de cerca de 1,7 GB a mais de memória. Outros modelos reparam sem ela. Com o FLUX.2 [klein] 9B e uma fotografia a preto e branco ou em sépia aparece um aviso: o 9B tinge-a na reparação, o 4B com o LoRA de consistência mantém a cor dela. |
| **Remover pó e riscos** | Sem nenhum modelo seu: pontinhos e riscos finos que se destacam de zonas calmas são encontrados e preenchidos a partir do que os rodeia (LaMa). Folhas e tecidos não são tocados, nem os olhos e a boca. **Sensibilidade** 0–100 % (predefinição 50 %); uma mais alta encontra pontinhos mais ténues e, de vez em quando, também um pequeno detalhe da foto (a pré-visualização mostra-o). |
| **Reconstruir detalhes suaves (IA)** | O Real-ESRGAN (o auxiliar de Ampliar, 64 MB) reconstrói contornos e texturas da foto inteira: esta é reduzida na medida em que está suave (**Suavidade da foto** × 1,25–3, predefinição × 2) e depois ampliada quatro vezes. **Intensidade** 20–100 %. Torna nítido o que a foto ainda mostra; a textura totalmente perdida (tecido, folhas) só *Reparar danos (IA)* a recria. |
| **Restaurar rostos (IA)** | O CodeFormer (0,4 GB, transferido uma vez) restaura rostos desfocados, retirados da foto antes das etapas de IA. **Fiel à foto** 50–100 % (predefinição 90 %): valores mais baixos inventam mais detalhes. **Intensidade** 20–100 % (predefinição 60 %). Rostos com menos de cerca de 14 píxeis não são tocados. A licença do CodeFormer só permite utilização não comercial. **Modelo de rostos**: CodeFormer (predefinição, mais nítido, mais contraste, alisa a pele mais velha) ou RestoreFormer++ (0,3 GB, transferido uma vez, Apache-2.0: mais suave, mantém mais as rugas dos rostos mais velhos; «Fiel à foto» não se aplica a ele). Ambos demoram cerca de um terço de segundo por rosto. |
| **Colorir uma foto a preto e branco** | O DDColor (0,9 GB, transferido uma vez) acrescenta cor ao brilho da foto, pelo que nenhuma forma ou detalhe pode mudar. **Intensidade da cor** 50–150 %. |
| **Menos grão, detalhes mais nítidos** | Sem modelo: o ruído do brilho é reduzido e os contornos ficam mais nítidos; a cor só é ligeiramente suavizada. **Intensidade** 10–100 %. |

**Os rostos** que o CodeFormer vai restaurar aparecem como quadros arredondados e numerados sobre a foto. Arraste um
quadro até ao rosto quando a deteção falhar, ou exclua um rosto com o respetivo **×**; **Procurar de novo** repõe os
quadros. Os rostos são encontrados pelo YuNet (um pequeno detetor de rostos, transferido uma vez).

**Tamanho do resultado**: *Igual à foto* ou *O dobro do tamanho*.

**Pré-visualizar** restaura apenas uma parte da foto, rapidamente: a que ampliou (⌘ + deslocar), caso contrário o
maior rosto (ou o centro), no máximo 768 píxeis. Não fica no histórico. Por cima do campo da nota, o **controlo de
comparação** mostra a pré-visualização ou o resultado mais recente da foto sobre o original: à esquerda da linha a
alteração, à direita o original; arraste a linha (ou mova-a com ← → quando estiver em foco); ⌘ + deslocar aplica zoom
aos dois.

**Num Mac com 16 GB** o reparo por IA também funciona: pinta com cerca de um megapíxel nas proporções da foto, e o
resultado é levado de volta ao tamanho da foto; assim, uma digitalização grande não precisa de mais memória do que uma
imagem normal do FLUX.2 [klein] (uma foto de 768 × 1024 com 12 GB mantidos livres: 5 minutos num M2).

**Pintar os danos**: com o pincel (como no Inpainting), pinte sobre riscos, vincos, manchas e furos. Aí a IA repara; no
resto, a foto fica como está. Antes de a IA ver a foto, os pontos pintados são preenchidos a partir da zona envolvente
pelo LaMa (um pequeno modelo de preenchimento, Apache 2.0, transferido uma vez; sem ele, é utilizado um preenchimento
mais simples), pelo que o modelo só precisa de os refinar. Sem pintura, a IA pode mexer na foto inteira, dentro da
alteração permitida.

**Limites de segurança** para a etapa de IA:

- **Manter o original fora dos danos pintados**: o resultado é montado a partir do original e dos pontos
  reparados.
- **Recusar resultados cujos rostos mudaram**: os rostos do resultado são comparados com os da foto.
- **Alteração permitida** (1–30 %, predefinição 6 %): quanto a estrutura da foto pode mudar.
- **Regras para a IA**: regras fixas que são sempre enviadas (apenas remover danos; manter a composição, cada pessoa,
  rosto, expressão, pose e cabelo, roupas, objetos e escritos; não acrescentar, remover nem inventar nada) e as suas
  **regras próprias**, por ex. *Manter o número da porta*. As regras próprias aplicam-se a todas as restaurações.

Um reparo que viole um limite de segurança é recusado, com o motivo.

**Predefinições** ajustam etapas, limites de segurança e a nota para os tipos comuns de fotografias antigas: *Preto e
branco, danificada*, *Preto e branco para cores*, *Dominante de cor (vermelha ou amarela)*, *Foto a cores desbotada*,
*Só colorir* e *Danos graves (vincos, buracos)*. Por baixo do campo da nota, **Guardar como predefinição** guarda as
etapas, os limites de segurança e a nota atuais com um nome à sua escolha; as predefinições próprias aparecem depois
das incorporadas e são apagadas com o respetivo **×**.

A **nota** é um campo de texto de três linhas (pode ser aumentado pelo canto inferior direito) para o que a foto
mostra, por ex. *uma fotografia de casamento dos anos 1950*; ajuda a IA.

### Digitalizações: fotografias de um scanner de mesa

![Digitalizações](images/screenshots/pt-PT/scans.jpg)

**Digitalizações** (no menu *Digitalizar*, abaixo de Restaurar) recorta as fotografias de digitalizações de scanner de mesa: o branco
da tampa do scanner à volta desaparece, cada fotografia é endireitada e várias fotografias numa digitalização passam a
ser um ficheiro cada. Arraste digitalizações PNG ou JPEG para a página ou escolha ficheiros ou uma pasta inteira com
**Carregar digitalizações …**; as fotografias são encontradas de imediato, sem IA (cerca de um segundo para uma
digitalização A4 a 600 dpi).

Cada fotografia recebe uma moldura numerada. Arraste a moldura para a mover, os cantos e margens para mudar o tamanho e
a pega redonda por cima para a endireitar à mão. **↻** roda 90° no sentido dos ponteiros do relógio uma fotografia que
estava de lado ou ao contrário; a seta no meio indica que lado fica em cima. **×** remove uma moldura e com **Nova
moldura** desenha uma sobre uma fotografia que não foi encontrada (pode acontecer com uma fotografia clara numa tampa
branca). A margem branca de papel das cópias antigas é recortada juntamente com a tampa. Uma fotografia dividida em duas molduras (uma faixa clara atravessa-a): remova as duas
e desenhe uma; duas fotografias a menos de um milímetro: desenhe uma moldura para cada.

**Exportar tudo** guarda cada fotografia como PNG com o nome da sua digitalização, por exemplo *Álbum 3 – Fotografia
1.png*, na pasta de exportação (Definições → Pastas → *Digitalizações recortadas*, por omissão `~/VulKara/scans`). Os
números seguem o lugar das fotografias na digitalização, linha a linha de cima para baixo. Uma digitalização de 16 bits
dá fotografias de 16 bits; DPI e perfil de cor são mantidos. Um ficheiro existente nunca é substituído: o novo recebe
(2), (3) …

**Restaurar no Restore** envia todas as fotografias exportadas para o Restaurar como lote, com **Também na pasta de
exportação** ligado: cada fotografia restaurada é copiada para lá como *… – restaurada.png*, ao lado da fotografia
recortada, que fica como está. As fotografias restauradas têm 8 bits por cor.
