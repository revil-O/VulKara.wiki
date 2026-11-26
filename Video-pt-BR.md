# Vídeo

![Vídeo](images/screenshots/pt-BR/video.jpg)

Cria um vídeo curto. Dois tipos de modelos fazem isso (Modelos → Recomendados):

- **LTX-2.3** (runtime MLX): um vídeo **com som**, só a partir do prompt ou de uma imagem inicial. O Gemma 3 12B lê o
  prompt; é um modelo auxiliar de 8,1 GB, baixado uma vez com o botão ao lado de Gerar (ou na página Modelos). Num
  Mac mini M4 com 16 GB, um clipe de dois segundos em 896 × 512 levou cerca de 5 minutos e um de cinco segundos cerca
  de 10; ocupou de 8 a 9,6 GB.
- **Wan 2.2** (runtime ComfyUI): a partir de uma imagem inicial, sem som. Num M2 com 24 GB, um clipe de um segundo em
  480p levou cerca de 8 minutos e um de cinco segundos 110 minutos (Wan 2.2 14B, 4 passos); o motor ocupou de 7 a
  10 GB.

- **Imagem inicial**: o primeiro quadro; o vídeo recebe as proporções dela. O Wan precisa de uma, o LTX-2.3 também
  começa só com o prompt.
- **Prompt**: o que acontece, como movimento, câmera, clima e, no LTX-2.3, o som: *a red fox trots through fresh snow
  at sunrise, soft crunching footsteps and distant birdsong*.
- **Duração**: 1–5 segundos, com o LTX-2.3 até 20 segundos (num Mac mini M4 com 16 GB, 10 s levaram cerca de 15 minutos e 20 s cerca de 35; a memória continua a mesma).
- **Quadros por segundo** (LTX-2.3): 24 ou 30 fps.
- **Resolução**: 480p ou 720p, com o LTX-2.3 num Mac a partir de 24 GB também 1080p (o LTX-2.3 arredonda os lados para passos de 64 px; com 16 GB, 1080p usou toda a memória e cerca de uma hora para 5 s).
- **Com som** (LTX-2.3): desligado, cria o vídeo sem faixa de som.
