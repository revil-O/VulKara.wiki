# Tela de IA

![Tela de IA](images/screenshots/pt-BR/canvas.jpg)

Uma superfície infinita na qual imagens são pintadas, estendidas e repintadas. O **quadro** laranja marca onde a
próxima imagem aparece. O que **Gerar** faz depende do que está dentro do quadro:

| No quadro | Resultado |
| --- | --- |
| nada | uma imagem nova |
| parte de uma imagem | a parte vazia é preenchida de modo a continuar a imagem (outpainting) |
| uma imagem com traços de máscara | a parte com máscara é repintada |
| uma imagem sem traços de máscara | uma variação (com **Alteração** 0,1–0,9) |

O painel sempre explica qual dessas opções vai acontecer.

**Ferramentas e teclas:**

| | |
| --- | --- |
| **Mover** (V) | Arraste uma imagem para movê-la. Arraste um canto da imagem selecionada para redimensioná-la: o canto oposto fica no lugar e as proporções são mantidas (segure ⇧ para proporções livres); o tamanho aparece abaixo dela. Arraste a borda do quadro, ou uma parte vazia dele, para mover o quadro (ele se alinha a 8 px). Arraste um espaço vazio para mover a visualização. |
| **Ajustar ao quadro** | Deixa a imagem selecionada tão grande quanto cabe no quadro, centralizada, com as proporções mantidas. |
| **Cantos do quadro** | As alças redondas nos cantos do quadro o redimensionam livremente: o canto oposto fica no lugar, os lados se alinham a 64 px, de 256 a 2048 px e no máximo o dobro dos pixels do modelo (SDXL: cerca de 2 megapixels), para que um Mac de 16 GB dê conta. O quadro passa a mostrar *livre*; um botão de proporção o redimensiona de novo. |
| **Pincel de máscara** (B) | Pinte a parte a ser repintada dentro do quadro. O tamanho do pincel vai de 8 a 200. |
| Rolagem / pinça, ⌘ + rolagem | A rolagem move a visualização; a pinça ou ⌘ + rolagem aplica zoom (5 %–400 %). |
| ⌫ | Remove a imagem selecionada. |
| ⌘Z | Desfazer (até 50 passos). |
| **Mostrar tudo** | Ajusta a visualização a todas as imagens. |

- **Adicionar imagem** coloca uma imagem no quadro, escolhida no seletor de imagens (do histórico ou do disco).
- Abaixo da superfície, uma faixa mostra a fila e os resultados recentes desta página, como nas outras páginas: uma
  tarefa em espera ou em andamento com seu progresso, uma imagem pronta para abrir na visualização grande. Uma imagem
  pronta também aparece na superfície, onde estava o quadro.
- **Exportar PNG** salva todas as imagens como um único arquivo PNG.
- **Quadro** define as proporções: 1:1, 3:4, 4:3, 16:9 ou 9:16, ou arraste os cantos do quadro para qualquer tamanho.
- Estender precisa de um modelo SDXL, SD 3.5, FLUX.1, Chroma ou Z-Image, ou de um modelo de inpainting. Os outros modelos são marcados com *(só imagens
  novas)*.
- A tela, incluindo suas imagens, visualização, prompt e modelo, é mantida depois de reiniciar.
