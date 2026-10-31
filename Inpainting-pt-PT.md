# Inpainting

![Inpainting](images/screenshots/pt-PT/inpaint.jpg)

Repinta uma parte de uma imagem e mantém o resto.

1. Escolha a imagem.
2. **Pintar** sobre a parte que deve mudar. **Apagar** retira a pintura. **Tamanho** define o pincel (1–30 % do lado
   menor da imagem). O botão da seta desfaz o último traço, e o caixote do lixo remove toda a pintura.
3. Descreva o que deve aparecer na parte pintada, ou deixe o prompt vazio para apenas remover algo.
4. **Alteração** (predefinição 100 %): valores mais baixos mantêm mais do que já existe.

Os modelos que fazem inpainting são SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image e Fibo 2.0. Modelos especiais de inpainting como o *SD 1.5
Inpainting* dão os contornos mais limpos. O Fibo 2.0 repinta a parte pintada como o prompt diz (*uma pequena cabana
vermelha*) e não usa **Alteração**; fora da máscara a imagem fica igual, píxel a píxel.
