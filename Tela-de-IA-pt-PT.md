# Tela de IA

![Tela de IA](images/screenshots/pt-PT/canvas.jpg)

Uma superfície infinita na qual as imagens são pintadas, prolongadas e repintadas. O **quadro** laranja marca onde
aparece a próxima imagem. O que **Gerar** faz depende do que está dentro do quadro:

| No quadro | Resultado |
| --- | --- |
| nada | uma imagem nova |
| parte de uma imagem | a parte vazia é preenchida de modo a continuar a imagem (outpainting) |
| uma imagem com traços de máscara | a parte com máscara é repintada |
| uma imagem sem traços de máscara | uma variação (com **Alteração** 0,1–0,9) |

O painel explica sempre qual destas opções vai acontecer.

**Ferramentas e teclas:**

| | |
| --- | --- |
| **Mover** (V) | Arraste uma imagem para a mover. Arraste um canto da imagem selecionada para a redimensionar: o canto oposto fica no lugar e as proporções são mantidas (mantenha ⇧ premida para proporções livres); o tamanho aparece por baixo dela. Arraste o limite do quadro, ou uma parte vazia dele, para mover o quadro (alinha-se a 8 px). Arraste um espaço vazio para mover a vista. |
| **Ajustar ao quadro** | Torna a imagem selecionada tão grande quanto cabe no quadro, centrada, com as proporções mantidas. |
| **Cantos do quadro** | As pegas redondas nos cantos do quadro redimensionam-no livremente: o canto oposto fica no lugar, os lados alinham-se a 64 px, de 256 a 2048 px e no máximo o dobro dos píxeis do modelo (SDXL: cerca de 2 megapíxeis), para que um Mac de 16 GB consiga. O quadro passa a mostrar *livre*; um botão de proporção volta a redimensioná-lo. |
| **Pincel de máscara** (B) | Pinte a parte a repintar dentro do quadro. O tamanho do pincel vai de 8 a 200. |
| Deslocar / juntar ou afastar os dedos, ⌘ + deslocar | Deslocar move a vista; juntar ou afastar os dedos ou ⌘ + deslocar aplica zoom (5 %–400 %). |
| ⌫ | Remove a imagem selecionada. |
| ⌘Z | Desfazer (até 50 passos). |
| **Mostrar tudo** | Ajusta a vista a todas as imagens. |

- **Adicionar imagem** coloca uma imagem no quadro, escolhida no seletor de imagens (do histórico ou do disco).
- Por baixo da superfície, uma faixa mostra a fila e os resultados recentes desta página, como nas outras páginas: uma
  tarefa em espera ou em curso com o seu progresso, uma imagem pronta para abrir na vista grande. Uma imagem pronta
  aparece também na superfície, onde estava o quadro.
- **Exportar PNG** guarda todas as imagens num único ficheiro PNG.
- **Quadro** define as proporções: 1:1, 3:4, 4:3, 16:9 ou 9:16, ou arraste os cantos do quadro para qualquer tamanho.
- Prolongar precisa de um modelo SDXL, SD 3.5, FLUX.1, Chroma ou Z-Image, ou de um modelo de inpainting. Os outros modelos são marcados com *(só imagens
  novas)*.
- A tela, incluindo as suas imagens, vista, prompt e modelo, é mantida depois de reiniciar.
