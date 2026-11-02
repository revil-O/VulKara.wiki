# Imagem para vídeo

![Imagem para vídeo](images/screenshots/pt-PT/video.jpg)

Transforma uma imagem num vídeo curto. Precisa do runtime ComfyUI e de um modelo Wan 2.2 (Modelos → Recomendados).

- **Imagem inicial**: o primeiro fotograma. O vídeo fica com as proporções dela.
- **Prompt**: o que acontece, como movimento, câmara e ambiente: *the astronaut slowly waters the plants, gentle
  camera push in*.
- **Duração**: 1–5 segundos.
- **Resolução**: 480p ou 720p.

O vídeo demora muito mais do que as imagens. Num M2 com 24 GB, um clip de um segundo em 480p demorou cerca de 8 minutos
e um de cinco segundos 110 minutos (Wan 2.2 14B, 4 passos); o motor ocupou entre 7 e 10 GB.
