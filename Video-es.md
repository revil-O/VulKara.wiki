# Vídeo

![Vídeo](images/screenshots/es/video.jpg)

Crea un vídeo corto. Lo hacen dos tipos de modelos (Modelos → Recomendados):

- **LTX-2.3** (runtime MLX): un vídeo **con sonido**, solo a partir del prompt o de una imagen inicial. Gemma 3 12B
  lee el prompt; es un modelo auxiliar de 8,1 GB que se descarga una vez con el botón junto a Generar (o en la página
  Modelos). En un Mac mini M4 con 16 GB, un clip de dos segundos a 896 × 512 tardó unos 5 minutos y uno de cinco
  segundos unos 10; ocupó entre 8 y 9,6 GB.
- **Wan 2.2** (runtime ComfyUI): a partir de una imagen inicial, sin sonido. En un M2 con 24 GB, un clip de un segundo
  a 480p tardó unos 8 minutos y uno de cinco segundos 110 minutos (Wan 2.2 14B, 4 pasos); el motor ocupó entre 7 y
  10 GB.

- **Imagen inicial**: el primer fotograma; el vídeo adopta sus proporciones. Wan necesita una, LTX-2.3 también
  empieza solo con el prompt.
- **Prompt**: lo que ocurre, como movimiento, cámara, ambiente y, con LTX-2.3, el sonido: *a red fox trots through
  fresh snow at sunrise, soft crunching footsteps and distant birdsong*.
- **Duración**: 1–5 segundos, con LTX-2.3 hasta 20 segundos (en un Mac mini M4 con 16 GB, 10 s tardaron unos 15 minutos y 20 s unos 35; la memoria no cambia).
- **Fotogramas por segundo** (LTX-2.3): 24 o 30 fps.
- **Resolución**: 480p o 720p, con LTX-2.3 en un Mac desde 24 GB también 1080p (LTX-2.3 redondea los lados a pasos de 64 px; con 16 GB, 1080p usó toda la memoria y una hora para 5 s).
- **Con sonido** (LTX-2.3): desactivado, crea el vídeo sin pista de sonido.
