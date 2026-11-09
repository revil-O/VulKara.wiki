# Inpainting

![Inpainting](images/screenshots/pt-PT/inpaint.jpg)

Repinta uma parte de uma imagem e mantém o resto.

1. Escolha a imagem.
2. **Pintar** sobre a parte que deve mudar. **Apagar** retira a pintura. **Tamanho** define o pincel (1–30 % do lado
   menor da imagem). O botão da seta desfaz o último traço, e o caixote do lixo remove toda a pintura.
3. Descreva o que deve aparecer na parte pintada, ou deixe o prompt vazio para apenas remover algo.
4. **Alteração** (predefinição 100 %): valores mais baixos mantêm mais do que já existe.

Os modelos que fazem inpainting são SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2 [klein] e
Fibo 2.0. O *SDXL Inpainting* (nos modelos recomendados) é treinado para isso e integra o novo de forma limpa, cerca de
1½ minuto por imagem num Mac mini com 16 GB; o FLUX.2 [klein] 4B demora cerca de 2 minutos e pinta mais pormenores; o *FLUX.1 Fill [dev]* (também recomendado, precisa de um token do Hugging Face) integra melhor, cerca de 13–14 minutos. Com o FLUX.1 [dev] ou [schnell] a página avisa que pode ficar um contorno ténue da parte pintada. Com
o prompt vazio a parte pintada é removida: o LaMa preenche-a primeiro a partir do que a rodeia e o modelo só a refina
(**Alteração** no máximo 40 %), assim nada de novo é inventado ali. O Fibo 2.0 repinta a parte pintada como o prompt diz (*uma pequena cabana
vermelha*) e não usa **Alteração**; fora da máscara a imagem fica igual, píxel a píxel.
