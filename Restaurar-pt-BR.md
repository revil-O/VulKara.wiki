# Restaurar

![Restaurar](images/screenshots/pt-BR/restore.jpg)

![Uma foto feita por IA, envelhecida e restaurada pelo VulKara: poeira e arranhões removidos, detalhes reparados, o rosto restaurado](images/restore_example.jpg)

**Várias imagens de uma vez** também funciona aqui, como em Melhorar: cada imagem é restaurada inteira com as etapas e
a nota escolhidas (uma máscara pintada e a pré-visualização pertencem a uma imagem e ficam de fora; os rostos são
procurados em cada imagem). O modelo de IA é carregado uma vez para o lote inteiro: num Mac mini de 16 GB seis imagens
com *Danos graves* levaram 153 s a primeira e cerca de 120 s cada uma das outras.

![Um lote de imagens em Restaurar](images/screenshots/pt-BR/restore_batch.jpg)

Restaura fotos antigas: dominantes de cor, cores desbotadas, imagens e rostos suaves e borrados, arranhões, vincos,
manchas, furos e preto e branco. Escolha a foto (ou solte-a sobre o campo) e pressione **Restaurar** ou ⌘↩. Uma foto em
preto e branco ou tonalizada é reconhecida e recebe *Colorir uma foto em preto e branco* ativado.

Uma foto com perfil de cor (Display P3, Adobe RGB ou HDR, como *Rec. 2020 PQ*, que alguns apps de ampliação e
iPhones gravam) é convertida primeiro para sRGB; lida sem o perfil, ela sairia sem vida e acinzentada. Isso vale para
todas as páginas que recebem uma imagem.

**Etapas** (qualquer combinação):

| Etapa | Como |
| --- | --- |
| **Corrigir dominante de cor e contraste** | Sem modelo: balanço de branco (uma dominante vermelha ou amarela é neutralizada; uma foto em preto e branco tonalizada fica cinza neutro), níveis e contraste local só no brilho. Os tons claros são comprimidos em vez de cortados, então um vestido branco mantém as dobras. **Intensidade** 20–100 % (padrão 80 %). |
| **Reparar danos (IA)** | Um modelo FLUX.2 edita a foto (Modelos → Recomendados: FLUX.2 [klein]). **Passos do modelo** 2–12. Sem pintura, ele repinta a foto inteira: roupas, folhas e fundos suaves ganham detalhes reais, mas os rostos podem virar os de outras pessoas; por isso, os rostos são tirados da foto antes do reparo quando *Restaurar rostos* está ativado. **LoRA de consistência (FLUX.2 [klein] 4B)**, ligada por padrão: a LoRA de lrzjason (Apache-2.0, 0,4 GB, baixada uma vez) mantém o reparo mais próximo da foto e os arranhões somem melhor; precisa de cerca de 1,7 GB a mais de memória. Outros modelos reparam sem ela. Com o FLUX.2 [klein] 9B e uma foto em preto e branco ou em sépia aparece um aviso: o 9B a tinge no reparo, o 4B com o LoRA de consistência mantém a cor dela. |
| **Remover poeira e arranhões** | Sem nenhum modelo seu: pontinhos e arranhões finos que se destacam de áreas calmas são encontrados e preenchidos a partir do que está em volta (LaMa). Folhas e tecidos não são tocados, nem os olhos e a boca. **Sensibilidade** 0–100 % (padrão 50 %); uma maior encontra pontinhos mais fracos e, de vez em quando, também um pequeno detalhe da foto (a prévia mostra isso). |
| **Reconstruir detalhes suaves (IA)** | O Real-ESRGAN (o auxiliar de Ampliar, 64 MB) reconstrói bordas e texturas da foto inteira: ela é reduzida na medida em que está suave (**Suavidade da foto** × 1,25–3, padrão × 2) e depois ampliada quatro vezes. **Intensidade** 20–100 %. Ele torna nítido o que a foto ainda mostra; a textura perdida por completo (tecido, folhas) só *Reparar danos (IA)* recria. |
| **Restaurar rostos (IA)** | O CodeFormer (0,4 GB, baixado uma vez) restaura rostos borrados, tirados da foto antes das etapas de IA. **Fiel à foto** 50–100 % (padrão 90 %): valores menores inventam mais detalhes. **Intensidade** 20–100 % (padrão 60 %). Rostos menores que cerca de 14 pixels não são tocados. A licença do CodeFormer só permite uso não comercial. **Modelo de rostos**: CodeFormer (padrão, mais nítido, mais contraste, alisa a pele mais velha) ou RestoreFormer++ (0,3 GB, baixado uma vez, Apache-2.0: mais suave, mantém mais as rugas dos rostos mais velhos; “Fiel à foto” não vale para ele). Os dois levam cerca de um terço de segundo por rosto. |
| **Colorir uma foto em preto e branco** | O DDColor (0,9 GB, baixado uma vez) adiciona cor ao brilho da foto, então nenhuma forma ou detalhe pode mudar. **Intensidade da cor** 50–150 %. |
| **Menos granulação, detalhes mais nítidos** | Sem modelo: o ruído do brilho é reduzido e as bordas ficam mais nítidas; a cor só é suavizada um pouco. **Intensidade** 10–100 %. |

**Os rostos** que o CodeFormer vai restaurar aparecem como quadros arredondados e numerados sobre a foto. Arraste um
quadro até o rosto quando a detecção errar, ou deixe um rosto de fora com o **×** dele; **Procurar de novo** traz os
quadros de volta. Os rostos são encontrados pelo YuNet (um pequeno detector de rostos, baixado uma vez).

**Tamanho do resultado**: *Igual à foto* ou *O dobro do tamanho*.

**Prévia** restaura só uma parte da foto, rapidamente: o que você ampliou (⌘ + rolar), senão o maior rosto (ou o
centro), no máximo 768 pixels. Ela não fica no histórico. Acima do campo da nota, o **controle de comparação** mostra a
prévia ou o resultado mais recente da foto sobre o original: à esquerda da linha a alteração, à direita o original;
arraste a linha (ou mova-a com ← → quando ela estiver em foco); ⌘ + rolar aplica zoom nos dois.

**Num Mac com 16 GB** o reparo por IA também funciona: ele pinta com cerca de um megapixel nas proporções da foto, e o
resultado é levado de volta ao tamanho da foto; assim, um escaneamento grande não precisa de mais memória do que uma
imagem comum do FLUX.2 [klein] (uma foto de 768 × 1024 com 12 GB mantidos livres: 5 minutos num M2).

**Pintar os danos**: com o pincel (como no Inpainting), pinte sobre arranhões, vincos, manchas e furos. Ali a IA
repara; no resto, a foto fica como está. Antes de a IA ver a foto, os pontos pintados são preenchidos a partir do
entorno pelo LaMa (um pequeno modelo de preenchimento, Apache 2.0, baixado uma vez; sem ele, é usado um preenchimento
mais simples), então o modelo só precisa refiná-los. Sem pintura, a IA pode mexer na foto inteira, dentro da alteração
permitida.

**Limites de segurança** para a etapa de IA:

- **Manter o original fora dos danos pintados**: o resultado é montado a partir do original e dos pontos
  reparados.
- **Recusar resultados cujos rostos mudaram**: os rostos do resultado são comparados com os da foto.
- **Alteração permitida** (1–30 %, padrão 6 %): o quanto a estrutura da foto pode mudar.
- **Regras para a IA**: regras fixas que são sempre enviadas (só remover danos; manter composição, cada pessoa, rosto,
  expressão, pose e cabelo, roupas, objetos e escritos; não adicionar, remover nem inventar nada) e as suas **regras
  próprias**, por ex. *Manter o número da casa*. As regras próprias valem para todas as restaurações.

Um reparo que viola um limite de segurança é recusado, com o motivo.

**Predefinições** ajustam etapas, limites de segurança e a nota para os tipos comuns de fotos antigas: *Preto e branco,
danificada*, *Preto e branco para cores*, *Dominante de cor (vermelha ou amarela)*, *Foto colorida desbotada*, *Só
colorir* e *Danos graves (vincos, furos)*. Abaixo do campo da nota, **Salvar como predefinição** guarda as etapas, os
limites de segurança e a nota atuais com um nome escolhido por você; as predefinições próprias aparecem depois das
embutidas e são apagadas com o **×** delas.

A **nota** é um campo de texto de três linhas (pode ser aumentado pelo canto inferior direito) para o que a foto
mostra, por ex. *uma foto de casamento dos anos 1950*; ela ajuda a IA.

### Digitalizações: fotos de um scanner de mesa

![Digitalizações](images/screenshots/pt-BR/scans.jpg)

**Digitalizações** (no menu *Digitalizar*, abaixo de Restaurar) recorta as fotos de digitalizações de scanner de mesa: o branco da
tampa do scanner em volta some, cada foto é endireitada e várias fotos numa digitalização viram um arquivo cada.
Arraste digitalizações PNG ou JPEG para a página ou escolha arquivos ou uma pasta inteira com **Carregar digitalizações
…**; as fotos são encontradas na hora, sem IA (cerca de um segundo para uma digitalização A4 a 600 dpi).

Cada foto recebe uma moldura numerada. Arraste a moldura para movê-la, os cantos e bordas para mudar o tamanho e a alça
redonda acima para endireitá-la à mão. **↻** gira 90° no sentido horário uma foto que estava de lado ou de cabeça para
baixo; a seta no meio indica qual lado fica em cima. **×** remove uma moldura e com **Nova moldura** você desenha uma
sobre uma foto que não foi encontrada (pode acontecer com uma foto clara numa tampa branca). A borda branca de papel das
cópias antigas é recortada junto com a tampa. Uma foto dividida em duas molduras (uma faixa clara a atravessa): remova as duas e desenhe
uma; duas fotos a menos de um milímetro: desenhe uma moldura para cada.

**Imagens e documentos fotografados.** Um quadro na parede, um cartaz, uma página sobre a mesa: **Fotografado …** (ao lado de **Carregar digitalizações …**), ou uma foto JPEG, PNG ou HEIC/HEIF de um celular arrastada para a página, não é lida como digitalização de scanner de mesa mas como imagem fotografada. O VulKara procura a página como um quadrilátero e a recorta como um retângulo reto em um só passo. O quadro tem **quatro cantos que você arrasta um a um**, e no app você troca um quadro entre *retângulo* e *quadrilátero*. A **Proporção** define a forma do resultado: *Como encontrado* (estimada a partir do próprio quadrilátero), *A4*, *A5*, *Carta*, *10 × 15* ou *Quadrado*. Dica: se a foto foi inclinada exatamente da frente para trás, a estimativa é incerta; escolha então um formato de papel. A página precisa se destacar do fundo e ocupar pelo menos cerca de um quinto da foto; se não for encontrada, ajuste o quadro manualmente.

![Digitalizações: uma imagem fotografada](images/screenshots/pt-BR/scans_photographed.jpg)

**Exportar tudo** salva cada foto como PNG com o nome da sua digitalização, por exemplo *Álbum 3 – Foto 1.png*, na pasta
de exportação (Ajustes → Pastas → *Pasta de exportação*, por padrão `~/VulKara/scans`; Revelar usa a mesma pasta). Os números seguem o lugar
das fotos na digitalização, linha por linha de cima para baixo. Uma digitalização de 16 bits dá fotos de 16 bits; DPI e
perfil de cor são mantidos. Um arquivo existente nunca é sobrescrito: o novo recebe (2), (3) …

**Restaurar no Restore** envia todas as fotos exportadas ao Restaurar como lote, com **Também na pasta de exportação**
ligado: cada foto restaurada é copiada para lá como *… – restaurada.png*, ao lado da foto recortada, que fica como
está. Fotos restauradas têm 8 bits por cor.

### Revelar: fotos RAW e HEIC

![Revelar](images/screenshots/pt-BR/develop.jpg)

**Revelar** (no menu, abaixo de Digitalizações) revela fotos RAW (DNG, NEF/NRW, CR2/CR3, ARW/SRF/SR2, RAF, RW2, ORF,
PEF, SRW, 3FR, IIQ, ERF, MOS, X3F) e as fotos HEIC/HEIF de celulares, sem tocar nos originais: os ajustes de cada foto
ficam na pasta de dados do VulKara, ao lado das suas fotos nada é gravado. Usa o Core Image da Apple no Mac, então não
há modelo nem nada para baixar. Quais câmeras funcionam depende da versão do macOS (o macOS 27.2 conhece 917 modelos de
câmera); uma câmera que o macOS não conhece é indicada claramente. A página existe só no app, não na interface web
remota.

Arraste fotos para a página ou escolha arquivos ou uma pasta inteira com **Carregar fotos …** (depois **Adicionar
fotos**). Escolha uma foto da lista e mude-a com os controles; a prévia acompanha em uma fração de segundo.

**Pastas e teclas.** Uma pasta arrastada ou escolhida entrega as suas fotos, ordenadas pelo nome com números
(IMG_2 antes de IMG_10), não as das subpastas; uma sem fotos avisa.
O VulKara recebe acesso só aos arquivos das fotos, nunca à pasta. Com a lista em foco, **↑** e **↓** escolhem a foto
anterior ou a seguinte (**Home** e **End** a primeira e a última), **Delete** tira a escolhida da lista (nunca do disco;
**Desfazer** no aviso a devolve ao seu lugar, com a marca e os ajustes) e a **barra de espaço** a marca ou desmarca; enquanto você digita num campo, como o nome de uma predefinição, as setas
ficam com o campo. Uma moldura de corte em que você clicou move-se com as setas 1 % da foto (com **⌥** 0,2 %); com **⇧**
as setas mudam o tamanho dela, também com uma proporção fixa.

**A lista de fotos.** Cada linha tem três controles lado a lado, todos com o nome do arquivo: a própria foto (abre-a), uma caixa para marcá-la e um botão para tirá-la da lista; a lista não é um listbox, então o VoiceOver e outros leitores de tela chegam a cada controle com **Tab** e leem o nome. As teclas acima funcionam como antes.

- **Auto** deixa o macOS sugerir valores; eles viram valores normais dos controles, que você pode mudar.
  **Redefinir** volta aos valores da câmera, incluindo corte e giro.
- **Luz**: *Exposição*, *Contraste*, *Realces*, *Sombras* e *Recuperar realces* (precisa do macOS 26 ou mais novo e de
  uma câmera que ofereça isso).
- **Cor**: *Temperatura*, *Matiz*, *Vibração*, *Saturação*.
- **Ruído e nitidez**: *Ruído (luminância)*, *Ruído (cor)*, *Nitidez*, *Detalhe* e *Moiré*, onde a câmera os oferece.
  **Lente**: *Correção da lente*, só onde a foto permite.
- **Cortar e girar**: uma proporção (ou *Livre*), um quarto de giro no sentido horário e *Endireitar*; a parte mais
  escura é cortada.
- **Antes / depois** compara a foto com a versão da câmera.
- **Predefinições** guardam os controles com um nome (salvar, aplicar, excluir), nunca o corte nem o giro.
- **Outras fotos**: **Aplicar a todas** copia os ajustes desta foto para as outras (ou para as marcadas); corte e giro
  só vão junto com a caixa **com corte e giro**.

**Exportar** salva as fotos como JPEG (sRGB, qualidade 92) ou TIFF 16 bits (Display P3) na pasta de exportação (Ajustes
→ Pastas → *Pasta de exportação*, a mesma que Digitalizações usa). Um arquivo existente nunca é sobrescrito: o novo
recebe (2), (3) … Todas as informações da câmera, inclusive a localização GPS, ficam nas fotos exportadas. Enquanto imagens estão sendo geradas, a exportação espera (*Esperando as
imagens terminarem …*) e depois começa; **Parar** a encerra. Uma foto cujo arquivo foi movido ou renomeado, ou cujo disco não está
conectado, é informada na hora como *não encontrada*.

Se algumas fotos não puderem ser exportadas (arquivo danificado, pasta cheia ou protegida), as outras são salvas mesmo
assim; a página mostra *n salvas, m com falha* com uma lista dos arquivos e dos motivos e a mantém até a próxima
exportação. **Continuar no Restore** e **Continuar no Enhance** perguntam então se devem seguir só com as salvas.
Depois de **Parar**, a página informa *n salvas, m não exportadas* e lista as fotos não exportadas; parar não conta
como falha, e os dois botões também perguntam antes.

**Continuar no Restore** e **Continuar no Enhance** exportam primeiro e abrem exatamente esses arquivos lá como lote. O
Restore também grava seus resultados na pasta de exportação (como Digitalizações); os resultados do Enhance vão para o
histórico como de costume.

Num Mac mini M4 de 16 GB, a primeira prévia de uma foto de 24 megapixels leva cerca de 0,3 s, cada mudança seguinte uma
fração disso, e seis fotos de 24 a 61 megapixels são exportadas em 2,0 s como JPEG ou 3,5 s como TIFF de 16 bits
([Medições](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md)).
