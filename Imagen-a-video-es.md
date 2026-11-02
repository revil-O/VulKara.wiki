# Imagen a vídeo

![Imagen a vídeo](images/screenshots/es/video.jpg)

Convierte una imagen en un vídeo corto. Necesita el runtime ComfyUI y un modelo Wan 2.2 (Modelos → Recomendados).

- **Imagen inicial**: el primer fotograma. El vídeo adopta sus proporciones.
- **Prompt**: lo que ocurre, como movimiento, cámara y ambiente: *the astronaut slowly waters the plants, gentle
  camera push in*.
- **Duración**: 1–5 segundos.
- **Resolución**: 480p o 720p.

El vídeo tarda mucho más que las imágenes. En un M2 con 24 GB, un clip de un segundo a 480p tardó unos 8 minutos y
uno de cinco segundos 110 minutos (Wan 2.2 14B, 4 pasos); el motor ocupó entre 7 y 10 GB.
