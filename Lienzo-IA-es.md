# Lienzo IA

![Lienzo IA](images/screenshots/es/canvas.jpg)

Una superficie infinita sobre la que se pintan, amplían y repintan imágenes. El **marco** naranja indica dónde aparece
la siguiente imagen. Lo que hace **Generar** depende de lo que hay dentro del marco:

| En el marco | Resultado |
| --- | --- |
| nada | una imagen nueva |
| en parte una imagen | la parte vacía se rellena de modo que continúe la imagen (outpainting) |
| una imagen con trazos de máscara | se repinta la parte enmascarada |
| una imagen sin trazos de máscara | una variación (con **Cambio** 0,1–0,9) |

El panel siempre explica cuál de estas cosas ocurrirá.

**Herramientas y teclas:**

| | |
| --- | --- |
| **Mover** (V) | Arrastra una imagen para moverla. Arrastra una esquina de la imagen seleccionada para cambiar su tamaño: la esquina opuesta se queda fija y se mantienen las proporciones (mantén ⇧ para proporciones libres); su tamaño aparece debajo. Arrastra el borde del marco, o una parte vacía de él, para mover el marco (se ajusta a 8 px). Arrastra un espacio vacío para mover la vista. |
| **Ajustar al marco** | Hace la imagen seleccionada tan grande como quepa en el marco, centrada y con sus proporciones. |
| **Esquinas del marco** | Los tiradores redondos de las esquinas del marco cambian su tamaño libremente: la esquina opuesta se queda fija, los lados se ajustan a 64 px, de 256 a 2048 px y como máximo el doble de los píxeles del modelo (SDXL: unos 2 megapíxeles), para que un Mac de 16 GB pueda seguir el ritmo. El marco indica entonces *libre*; un botón de proporción le da un tamaño nuevo. |
| **Pincel de máscara** (B) | Pinta dentro del marco la parte que se va a repintar. El tamaño del pincel es 8–200. |
| Desplazamiento / pellizcar, ⌘-desplazamiento | El desplazamiento mueve la vista; pellizcar o ⌘-desplazamiento hace zoom (5 %–400 %). |
| ⌫ | Elimina la imagen seleccionada. |
| ⌘Z | Deshacer (hasta 50 pasos). |
| **Mostrar todo** | Ajusta la vista a todas las imágenes. |

- **Añadir una imagen** coloca una imagen en el marco, elegida en el selector de imágenes (del historial o del disco).
- Debajo de la superficie, una fila muestra la cola y los resultados recientes de esta página, como en las demás
  páginas: una tarea en espera o en curso con su progreso, una imagen terminada para abrir en la vista grande. Una
  imagen terminada también aparece en la superficie, donde estaba el marco.
- **Exportar PNG** guarda todas las imágenes como un solo archivo PNG.
- **Marco** ajusta las proporciones: 1:1, 3:4, 4:3, 16:9 o 9:16, o arrastra las esquinas del marco para cualquier
  tamaño.
- Para ampliar hace falta un modelo SDXL, SD 3.5, FLUX.1, Chroma o Z-Image, o un modelo de inpainting. Los demás
  modelos aparecen marcados con *(solo imágenes nuevas)*.
- **Ampliar con FLUX.2 [klein] 4B** usa el LoRA de outpainting de fal (73 MB, se descarga la primera vez): la parte
  nueva continúa las líneas, la luz y las personas de la imagen, también una persona cortada por el borde. La imagen
  misma queda igual píxel a píxel, solo se pinta la parte nueva; el prompt es opcional y se añade al del LoRA. Unos
  105–125 s y 10 GB en un Mac mini con 16 GB. Los bordes muy anchos (un cuarto de la imagen en cada lado) pueden
  desviarse de color. Con FLUX.2 [klein] 9B elegido, la ampliación sin LoRAs propios se hace con un klein 4B instalado
  y el LoRA (9B dejó el borde borroso en 7 de 10 imágenes de prueba); la nota del trabajo lo indica. Con LoRAs propios o
  sin un klein 4B, 9B amplía por sí mismo, sin el borde borroso.

  ![Ampliar con FLUX.2 [klein] 4B](images/screenshots/es/canvas_extend.jpg)
- El lienzo, con sus imágenes, la vista, el prompt y el modelo, se conserva tras reiniciar.
