# Vídeo

![Vídeo](images/screenshots/pt-PT/video.jpg)

Cria um vídeo curto. Há dois tipos de modelos que o fazem (Modelos → Recomendados):

- **LTX-2.3** (runtime MLX): um vídeo **com som**, só a partir do prompt ou de uma imagem inicial. O Gemma 3 12B lê o
  prompt; é um modelo auxiliar de 8,1 GB, transferido uma vez com o botão ao lado de Gerar (ou na página Modelos). Num
  Mac mini M4 com 16 GB, um clip de dois segundos em 896 × 512 demorou cerca de 5 minutos e um de cinco segundos
  cerca de 10; ocupou entre 8 e 9,6 GB.
- **Wan 2.2** (runtime ComfyUI): a partir de uma imagem inicial, sem som. Num M2 com 24 GB, um clip de um segundo em
  480p demorou cerca de 8 minutos e um de cinco segundos 110 minutos (Wan 2.2 14B, 4 passos); o motor ocupou entre 7 e
  10 GB.

- **Imagem inicial**: o primeiro fotograma; o vídeo fica com as proporções dela. O Wan precisa de uma, o LTX-2.3
  também começa só com o prompt.
- **Prompt**: o que acontece, como movimento, câmara, ambiente e, no LTX-2.3, o som: *a red fox trots through fresh
  snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Duração**: 1–5 segundos.
- **Resolução**: 480p ou 720p (o LTX-2.3 arredonda os lados a passos de 64 px).
- **Com som** (LTX-2.3): desligado, cria o vídeo sem faixa de som.
