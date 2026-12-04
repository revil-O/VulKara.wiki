# Ampliar

![Ampliar](images/screenshots/es/upscale.jpg)

Amplía una imagen 2× o 4× y añade detalle, con Real-ESRGAN x4plus (64 MB, BSD-3, se descarga la primera vez que se
usa) a través del runtime ComfyUI.

- **Ampliar**: botones predefinidos ×1,5, ×2, ×2,2, ×2,5, ×3, ×3,5 y ×4, y un control deslizante en pasos de 0,1
  para cualquier valor intermedio. El modelo siempre trabaja a 4×; un factor menor reduce su resultado después (más
  limpio que ampliar de forma normal).
- Una imagen de más de 2048 px en el lado más largo se reduce primero a 2048; el resultado sigue siendo el factor
  elegido por tu imagen, hasta cuatro veces la reducida (la nota del resultado lo indica).
- La vista grande de cualquier imagen tiene un botón **Ampliar** que envía la imagen aquí.

### Mejorar: herramientas de fotos

![Mejorar](images/screenshots/es/enhance.jpg)

**Mejorar** (en Editar) trabaja sobre una foto con modelos pequeños en este Mac: sin prompt, sin modelo de
difusión, y cada resultado pasa por la cola, el filtro de contenido y el historial como cualquier otro. La lista de la
derecha muestra cada herramienta con unas pocas palabras y dónde se ejecuta: **GPU** (los pesos originales de PyTorch
a través de spandrel) o **CPU** (un modelo ONNX), en una etiqueta violeta o turquesa. Su insignia (i) tiene el resto:
el modelo, lo que hace en detalle, los límites de tamaño y el tamaño de descarga, y, bajo una línea, la licencia, su
nota y el origen.

| Herramienta | Qué hace | Se ejecuta en | Tamaño · licencia |
| --- | --- | --- | --- |
| **Líneas convergentes** | endereza las verticales convergentes de edificios fotografiados desde abajo o desde arriba, sin modelo; las esquinas vacías se recortan. **Intensidad** fija cuánto (70–90 % suele verse más natural). Una foto sin verticales claras, o tomada casi en vertical hacia arriba, queda igual | CPU | integrada · VulKara |
| **Horizonte** | endereza una foto torcida (horizonte, orilla, edificios), sin modelo. **Automático** mide la inclinación a partir de las líneas largas de la foto; desactivado, ajustas el **Ángulo** a mano (±15°, pasos de 0,1°). Una foto sin horizonte claro ni verticales claras queda igual, y el resultado lo indica | CPU | integrada · VulKara Un horizonte brumoso (cielo gris sobre mar gris) a menudo no se detecta: entonces ajusta el ángulo a mano. |
| **Distorsión del objetivo** | elimina la distorsión de barril (gran angular, cámaras de acción) y de cojín, también en JPEG, HEIC y PNG, sin RAW. **Automático** la mide a partir de las líneas rectas largas de la foto; desactivado, el control **Intensidad** (de −100 a +100; 0 = nada, más = barril, menos = cojín) la ajusta a mano. Una foto sin líneas rectas largas queda igual; las fotos de ojo de pez no son para esto | CPU | integrada · VulKara |
| **Enfocar (NAFNet)** | elimina el desenfoque de fotos movidas o ligeramente desenfocadas | CPU | 92 MB · MIT |
| **Reducir ruido (SCUNet)** | elimina el ruido de fotos reales (ISO alto, poca luz) | GPU | 72 MB · Apache-2.0 |
| **Ampliar ×4 (SwinIR)** | amplía fotos reales cuatro veces y recrea el detalle fino; una imagen de más de 2048 px en el lado más largo se reduce primero a 2048 (la nota del resultado lo indica), así que los resultados llegan como máximo a 8192 px | GPU | 67 MB · Apache-2.0 |
| **Limpiar JPEG (FBCNN)** | elimina los bloques y halos de una compresión JPEG fuerte; detecta la calidad por sí misma | GPU | 288 MB · Apache-2.0 |
| **Quitar fondo (BiRefNet)** | el sujeto principal sobre un fondo transparente, o su máscara | CPU | 115 MB · MIT |
| **Seleccionar objetos (SAM 2.1)** | haz clic en lo que quieres seleccionar (⌥-clic en lo que no forma parte de ello) | CPU | 155 MB · Apache-2.0 |

- **Bordes** (Líneas convergentes, Horizonte y Distorsión del objetivo): al girar o enderezar una foto quedan esquinas
  vacías. **Recortar** (por defecto) las corta, la foto queda algo más pequeña. **Rellenar** deja que LaMa, el modelo de
  Restaurar, las pinte a partir de la imagen; funciona hasta cerca de un 12 % de superficie vacía, con más se recorta y
  el resultado lo indica (igual si el modelo no se puede cargar). LaMa se descarga una vez (0,2 GB) al usarlo por primera
  vez. **Transparente** deja las esquinas vacías (un PNG con esquinas transparentes); el botón **Rellenar bordes con un
  modelo de imagen** bajo el resultado abre entonces [Inpainting](Inpainting-es#6-inpainting) con la imagen y las esquinas vacías como
  máscara. Transparente se ofrece para una sola imagen, no en un lote. Rellenar funciona bien en cielo y superficies
  parecidas; en edificios junto al borde la zona rellenada puede verse lechosa, ahí es mejor Recortar o un modelo de imagen.
- **Automático** (Horizonte, Distorsión del objetivo) trabaja imagen por imagen, también en un lote; un ángulo o una
  intensidad ajustados a mano valen para todas las imágenes. Lo medido está en la nota del resultado (por ejemplo
  *Horizonte enderezado 2,3°*).

![Mejorar: Horizonte, Distorsión del objetivo y Bordes](images/screenshots/es/enhance_geometry.jpg)

- **Descargar** obtiene una herramienta una sola vez de su editor en una versión fija y comprobada (un commit de
  Hugging Face o un archivo de una release de GitHub con su suma de verificación); las seis son de uso libre, también
  comercial. El icono de la papelera traslada una herramienta instalada a la Papelera. Las herramientas de GPU
  necesitan el runtime Diffusers con spandrel: un runtime más antiguo ofrece la actualización en Ajustes → Runtimes.
- **Intensidad** mezcla el resultado de Enfocar, Reducir ruido o Ampliar con el original (100 % = solo el resultado de
  la herramienta).
- **Calidad JPEG** (Limpiar JPEG): *Auto* deja que la herramienta estime cuánto se comprimió la imagen. Los botones
  10–90 y un control deslizante la ajustan a mano: una calidad más baja limpia con más fuerza (bloques, halos, pero
  también detalle fino), una más alta, con más suavidad.
- **Carácter** (Reducir ruido): *Natural* mantiene la foto fiel; *Nítido* usa los pesos GAN de SCUNet, más nítido, con
  textura fina inventada donde había ruido. Nítido se descarga una vez (72 MB) la primera vez que se usa.
- **Carácter** (Ampliar ×4): *Estándar* es SwinIR; *Natural (lento)* usa 4xBHI_dat2_real de Philip Hofmann
  (CC BY 4.0), que conserva la textura más natural (asfalto, ladrillo, follaje) pero tarda unas tres veces más; en
  imágenes con mucho ruido puede convertir el ruido en una cuadrícula fina, ahí Estándar es mejor. Se descarga una vez
  (140 MB) la primera vez que se usa. En un Mac mini de 16 GB una foto de 512 px pasó a 2048 px en unos 24 s,
  incluida la primera descarga (MEASUREMENTS 7ce).

  ![Ampliar ×4 con Natural (lento)](images/screenshots/es/enhance_natural.jpg)

- *Detallado (IA, muy lento)* usa SeedVR2-3B de ByteDance Seed (Apache-2.0), un modelo de difusión que funciona con el
  entorno MLX: reconstruye caras, follaje y estructuras finas claramente mejor que los otros dos, pero **inventa
  detalles**: textos, matrículas y estructuras pequeñas pueden salir distintos que en la foto (el **!** junto a
  Carácter lo indica). No para documentos, textos ni fotos de prueba. Se descarga una vez (7,3 GB) la primera vez que
  se usa; el modelo de imagen cargado antes se libera mientras trabaja. En un Mac mini de 16 GB una foto de 512 px pasó
  a 1024 px en unos 40 s y a 2048 px en unos 2 minutos, con 11,3 GB de memoria como máximo; el resultado tiene como
  máximo 2048 px en el lado más largo (MEASUREMENTS 7cl).

  ![Ampliar ×4 con Detallado (IA, muy lento)](images/screenshots/es/enhance_detailed.jpg)

- **Carácter** (Quitar fondo): *Estándar* es BiRefNet; *Apple Vision (rápido)* usa el detector de sujetos integrado en
  macOS, el mismo que *Seleccionar sujeto* en el pincel de máscara: unos 0,2 s en lugar de 5 s y casi nada de memoria
  en lugar de unos 9 GB, nada que descargar. Con un sujeto claro ambos recortan igual de bien (el borde de Apple Vision
  es algo más suave); con varias cosas conserva todo lo que está en primer plano (un grupo entero, el plato junto al
  vaso), mientras BiRefNet toma lo más llamativo, y en una imagen sin un sujeto claro no encuentra nada y lo dice:
  entonces elige Estándar (MEASUREMENTS 7cm).

  ![Quitar fondo con Apple Vision (rápido)](images/screenshots/es/enhance_vision.jpg)

**Varias imágenes a la vez.** *Varias imágenes …* en el campo de imagen vacío (o más de una imagen arrastrada a él)
crea un lote: las imágenes elegidas, o todas las imágenes de una carpeta elegida (sin subcarpetas), hasta 100,
aparecen como lista. Los ajustes de la derecha valen para cada una; *Aplicar a todas* pone un trabajo por imagen en la
cola y se ejecutan una tras otra. *Cancelar el resto* quita los que aún esperan. Una imagen que la herramienta no
acepta (Apple Vision no encuentra sujeto) falla sola con su mensaje y las demás siguen. *Seleccionar objetos* necesita
clics en cada imagen y por eso no funciona en un lote. En un Mac mini de 16 GB, Reducir ruido tardó 66 s para 12
imágenes de 1024 px.

![Un lote de imágenes en Mejorar](images/screenshots/es/enhance_batch.jpg)
- **Ampliar** (herramientas que amplían, como Ampliar ×4): los mismos botones predefinidos y el mismo control
  deslizante que en la página Ampliar; el resultado tiene ese múltiplo del tamaño de tu imagen.
- **Quitar fondo**: *Transparente* da un PNG con fondo transparente; *Máscara*, la máscara en blanco y negro.
- **Seleccionar objetos**: cada clic afina la selección, que se muestra sobre la imagen (todo lo demás atenuado).
  **Recortar** y **Guardar máscara** crean una imagen de ella; **Pintar en Inpainting** abre la página Inpainting con
  la imagen y la selección ya pintada como máscara, lista para volver a pintarse.
- **Importar un archivo de modelo**: otros modelos de fotos, si su licencia lo permite. Los pesos de PyTorch (.pth,
  .safetensors) se ejecutan en la GPU cuando spandrel conoce la arquitectura (ESRGAN, SwinIR, HAT, DAT, NAFNet, SCUNet,
  FBCNN, SPAN, OmniSR y otras; imagen en color de entrada y de salida, ampliando 1, 2, 3, 4 u 8 veces); los archivos
  .pth se leen sin ejecutar el código que pudieran contener. Los modelos ONNX se ejecutan en la CPU y se comprueban
  primero: una imagen de entrada (1 × 3 × alto × ancho), una imagen de salida (del mismo tamaño o 2, 3, 4 u 8 veces
  mayor) o una máscara, valores 0–1 o 0–255; se rechazan los modelos con operadores propios. Las imágenes grandes se
  procesan por partes.
- Tiempos aproximados en un M2 para una foto de 768 × 768: Limpiar JPEG 2 s, Reducir ruido 4 s, Quitar fondo 8 s,
  Enfocar 15 s, Ampliar ×4 35 s; un clic al seleccionar, unas centésimas de segundo.
