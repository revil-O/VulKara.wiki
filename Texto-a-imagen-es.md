# Texto a imagen

![Texto a imagen](images/screenshots/es/text.jpg)

Describe la imagen en el campo del prompt y pulsa **Generar** (o ⌘↩). Los resultados aparecen debajo del prompt como
miniaturas. Una tarea en curso muestra su progreso en su miniatura, y una tarea en espera, su puesto en la cola. Haz
clic en una miniatura para abrirla en la [vista grande](La-vista-grande-es#18-la-vista-grande).

- **×** en la esquina de una miniatura la quita de la lista (la imagen se queda en el historial); en una tarea en
  curso, la cancela. Las tareas canceladas y fallidas se quitan del mismo modo.
- Una miniatura de tarea muestra lo esencial. El puntero sobre su **ⓘ** abre todos los detalles: el prompt completo,
  tamaño, pasos y seed, una nota sobre cómo se hizo y el error completo de una tarea fallida.
- Una **ⓘ** en una imagen abre su nota del mismo modo, por ejemplo cuando se hizo con Diffusers en lugar de MLX.
- **Rápido (8 pasos)** (FLUX.1 [dev] y sus fine-tunes, bajo Pasos): la imagen en 8 pasos en lugar de 20–50, con el
  LoRA Turbo-Alpha de alimama y la guidance 3,5 de su ficha; pasos y guidance los fija la opción. En un Mac mini con
  16 GB una imagen de 1024 px tardó 4:18 en lugar de 11:04 min (28 pasos); cambia la composición, la calidad se mantiene.
  El LoRA se descarga una vez en tus LoRAs con el botón junto a la opción (694 MB, la licencia no comercial de FLUX.1
  [dev]).
- **Ampliador de prompts** (FLUX 3 Image Klein, Texto a imagen, junto a Generar): FLUX 3 está entrenado con
  descripciones completas de escenas; el ampliador de Black Forest Labs (4 bits, MLX) escribe primero una a partir de
  tu prompt – motivo, entorno, luz, cámara, colores. Un prompt que ya es una descripción completa se usa tal cual,
  igual que el de una edición con imagen. Se descarga una vez (5,7 GB) con el botón junto a la opción o en la página
  Modelos (modelos auxiliares); ocupa la memoria solo para el prompt (unos 30 s) y luego se libera, y la descripción
  que escribió pasa a ser la nota de la imagen.

  ![Texto a imagen con FLUX 3: la opción Ampliador de prompts junto a Generar](images/screenshots/es/generate_upsampler.jpg)

- **Mejorador de prompts** (ERNIE-Image, Texto a imagen, junto a Generar): la misma opción ejecuta con ERNIE-Image
  el mejorador de Baidu (Ministral 3 3B, 16 bits, 7,7 GB descargados una vez), que reescribe un prompt corto como una
  descripción rica; desactivado, el prompt va tal como está escrito. La descripción pasa a ser la nota de la imagen; en
  un Mac de 16 GB el modelo de imagen se descarga de la memoria mientras el mejorador escribe. Escribe en inglés, sea cual sea el idioma del prompt; alrededor
  de un minuto en un M2.

- **Etiqueta IA de la UE** (junto a Generar): coloca de forma visible el icono de la Comisión Europea para contenido
  de IA en la esquina inferior derecha de cada imagen. *AI GENERATED* para imágenes creadas a partir de un prompt
  (Texto, Ilusión), *AI MODIFIED* cuando se modifica una imagen tuya (Imagen, Inpainting), o el *AI* redondo. **Tono
  automático** usa el icono negro en una esquina clara y el blanco en una esquina oscura; *Oscuro* y *Claro* lo fijan.
  Tamaños pequeño, mediano y grande; **Discreto** es el icono con un 50 % de transparencia. Una vista previa muestra el
  icono elegido. Se coloca en cuanto el filtro de contenido ha dado por buena la imagen; de todos modos, cada imagen
  lleva la nota en su archivo. No para vídeos.
- Una imagen etiquetada conserva una copia sin la etiqueta (en la carpeta oculta `.unlabelled` junto a ella). Si se
  usa como entrada de Imagen, Inpainting, Mejorar, Ampliar o Restaurar, se toma esa copia, de modo que la imagen nueva
  recibe una sola etiqueta en lugar de que se transparente la antigua. Trasladar a la Papelera una entrada del
  historial con sus archivos traslada también la copia.

  ![El interruptor de la etiqueta](images/screenshots/es/ai_label.jpg)

  ![Los detalles de una tarea, abiertos con el puntero sobre su ⓘ](images/screenshots/es/job_details.jpg)

| Ajuste | Rango | Qué hace |
| --- | --- | --- |
| **Modelo** | modelos de imagen instalados | El modelo decide la mayor parte del aspecto. Consulta [Cambiar de modelo](#cambiar-de-modelo) para ver qué cambia con él. |
| **Estilo** | 20 estilos en 4 grupos | Envuelve el prompt en una plantilla de estilo, consulta [Estilos](Estilos-es#4-estilos). |
| **Tamaño** | 1:1, 4:3, 3:2, 16:9, 3:4, 2:3, 9:16 | Cada botón muestra sus proporciones. El tamaño se elige para que coincida con el número de píxeles para el que se entrenó el modelo. El ancho y el alto también se pueden elegir directamente. |
| **Pasos** | 1–80 | Más pasos dan más detalle, hasta cierto punto. 20–30 va bien para la mayoría de los modelos; los modelos turbo necesitan 4–8, y más solo tardan más. |
| **Guidance** | 0–20, en pasos de 0,1 | Con qué fidelidad sigue la imagen al prompt. La regla sobre el control deslizante marca 0, 5, 10, 15 y 20. SDXL funciona mejor con 5–7, SD 1.5 con 7–9, FLUX con 3–4. |
| **Control** | Ninguno, Pose, Profundidad, Bordes, Dibujo lineal, Garabato, Tile | Guía la composición con una imagen de control, ver más abajo. Solo aparece si el modelo lo admite. |
| **Sampler** | depende de la familia | El método que elimina el ruido paso a paso. *Predeterminado* es el del propio modelo. La segunda lista ajusta el programa de ruido (Karras, Exponential, Beta); está desactivada mientras el sampler sea *Predeterminado*. |
| **Seed** | número o vacío | La misma seed con los mismos ajustes da la misma imagen. Vacío significa aleatorio; el botón del dado la vuelve a poner en aleatorio. |
| **Semillas** (varias imágenes) | Contando hacia arriba o Cada una al azar | Contando hacia arriba: las imágenes toman la seed, luego seed + 1, + 2 … Cada una al azar: cada imagen recibe su propia seed aleatoria. El historial guarda la seed de cada imagen, así que «Generar de nuevo» repite exactamente esa imagen. |
| **Imágenes** | 1–20 | Cuántas imágenes se crean, cada una con su propia seed. |
| **LoRAs** | hasta 3 | Complementos que enseñan al modelo un estilo, una persona o un objeto, cada uno con su propio peso (−2 a 2; los botones − y + de al lado la cambian en décimas, también en el móvil). Solo se ofrecen LoRAs de la familia del modelo. |
| **No en la imagen** | texto | El prompt negativo: lo que no debe aparecer. Solo aparece si el modelo admite uno. |

### Refinar caras (SD 1.5, SDXL)

SD 1.5 y SDXL suelen pintar las caras pequeñas borrosas o deformadas (imágenes de cuerpo entero, grupos, calles). Con
**Refinar caras**, después de la imagen cada una de las cuatro caras más grandes se vuelve a pintar: la zona que la
rodea a tamaño completo, con el mismo modelo, prompt y semilla a una **Intensidad** del 40 % (20–60 %), y se devuelve
con un borde suave. Una cara que ya ocupa gran parte de la imagen (un retrato) se queda como está; la nota del
trabajo dice cuántas caras se refinaron. El detector de caras (YuNet, MIT, 0,2 MB) se descarga una vez; no hace falta
ningún otro modelo y la memoria queda como para la propia imagen.

En un Mac mini de 16 GB cada cara tardó unos 10–25 s con SD 1.5 y 40–70 s con SDXL (MEASUREMENTS 7cf). En una
multitud, una cara diminuta se pinta junto con su cabeza, así que un transeúnte borroso puede convertirse en otra
persona. Solo para modelos SD 1.5 y SDXL en el motor Diffusers, en Texto a imagen e Imagen a imagen.

![Refinar caras](images/screenshots/es/generate_face_detail.jpg)

### Cambiar de modelo

El primer modelo de una página trae sus propios pasos, guidance y tamaño. A partir de ahí, elegir otro modelo conserva
los ajustes, para poder comparar modelos con los mismos:

- **Pasos, guidance, seed y tamaño** se quedan como están. Si difieren de lo que sugiere el modelo nuevo, aparece una
  **!** naranja sobre los controles deslizantes junto a **Valores del modelo**: el puntero sobre ella muestra la
  sugerencia (*Este modelo sugiere 4 pasos y guidance 0, 1024×1024*), y el botón la aplica.
- **De dónde viene la sugerencia**: si la ficha del modelo los nombra, los pasos, la guidance, el sampler, el
  recorrido de sigmas y el prompt negativo de su creador se leen al importarlo y pasan a ser los valores propios del
  modelo; el aviso nombra entonces también el sampler (*Su creador recomienda el sampler DPM++ SDE Karras.*), y
  **Valores del modelo** lo aplica con el resto. Un modelo cuya ficha no dice nada conserva los valores que VulKara
  tiene para su familia.
- **Los valores para los que el modelo no está hecho** reciben una **!** naranja junto a *Pasos* o *Guidance*, con un
  botón que aplica el valor propio del modelo: más del doble de los pasos para los que está hecho un modelo destilado
  (*Hecho para 4 pasos: más pasos tardan más sin dar una imagen mejor.*), guidance en un modelo que no tiene
  (FLUX.1 [schnell], un FLUX.2 [klein] destilado) y guidance por encima de 1 en un modelo hecho sin ella (SDXL Turbo,
  Z-Image-Turbo, Chroma1-Flash), donde cada paso se calcula dos veces. En el Lienzo, la **!** aparece junto a *Pasos*.
- Solo cambia un **tamaño** que el modelo nuevo no puede calcular, al más cercano que sí puede con las mismas
  proporciones (SD 1.5 llega hasta 768 px). De vuelta en un modelo que sí puede, regresa el tamaño elegido antes, salvo
  que lo hayas cambiado entretanto.
- **Sampler**: el sampler elegido sigue elegido. Un modelo que no lo tiene se ejecuta con su predeterminado; una **!**
  naranja junto a *Sampler* lo indica al pasar el puntero. Al volver, regresa.
- **Solo los samplers del creador**: si la ficha del modelo nombra los samplers con los que su creador lo usa, la lista
  muestra solo esos, con *Estándar* (el recomendado) primero; un (i) junto a *Sampler* lo indica. Si la ficha no nombra
  ninguno, se mantiene la lista completa.
- Lo que el modelo nuevo no admite se quita: LoRAs de otra familia y un tipo de control que no tiene. El prompt
  negativo propio de un modelo solo se rellena si el campo está vacío.
- Un modelo que la app ha reconocido pero aún no puede ejecutar lo indica en la página antes de enviar nada.

### Imágenes de control (ControlNet)

**Control** mantiene la composición de una imagen de control:

![Una pose dibujada en el Editor de poses (izquierda) y la imagen SDXL creada con ella (derecha)](images/controlnet_example.jpg)


| Tipo | Imagen de control | SD 1.5 | SDXL | SD 3.5 M | SD 3.5 L | FLUX.1 |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| Pose | un esqueleto del [Editor de poses](Editor-de-poses-es#11-editor-de-poses), o una foto cuya pose se detecta | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> |
| Profundidad | un mapa de profundidad, o una foto cuya profundidad se estima | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> |
| Bordes (Canny) | bordes blancos sobre negro, o una foto cuyos bordes se trazan | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> |
| Dibujo lineal | un dibujo de líneas, o una foto convertida en uno | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> |
| Garabato | un boceto aproximado, o una foto reducida a uno | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | | | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> |
| Tile | una imagen cuyo contenido se conserva mientras se repintan los detalles | | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | | <img src="images/icons/check.svg" width="14" height="14" alt="sí"> | |

- Deja activado **Es una foto: prepararla primero** cuando la imagen de control sea una foto normal. Desactívalo
  cuando la imagen de control ya sea un esqueleto, un mapa de profundidad o una imagen de bordes.
- **Modelo de profundidad** (con Profundidad y una foto): *Small* (rápido, por defecto) o *Base* (bordes más finos: pelo, plantas, postes finos; 0,2 s, se descarga una vez, 390 MB, licencia no comercial).
- **Peso** (0–2) ajusta con qué rigor sigue el resultado a la imagen de control.
- El modelo de control se descarga la primera vez que se usa.

### Texto y composiciones (MOSS-Image)

MOSS-Image escribe texto en la imagen (inglés y chino): entre comillas, con saltos de línea donde correspondan. Una
composición fija dónde va cada cosa: el prompt es entonces el JSON que escribe el nodo *MOSS-Image Layout Prompt* de
ComfyUI, con una descripción de toda la imagen y una entrada por caja. Una caja es `[arriba, izquierda, abajo, derecha]`
en píxeles desde el centro de la imagen (un póster de 768 px va de −384 a 384); una entrada es `text` (con el texto a
escribir), `object` o `character`:

```json
{"summary":{"caption":"A poster for a bakery, warm morning light, clean typography"},
 "items":[{"label":"text","caption":"headline in bold serif letters","text":"FRESH BREAD","bbox":[-340,-300,-220,300]},
          {"label":"object","caption":"a round loaf of sourdough bread on a wooden board","bbox":[-150,-250,250,250]},
          {"label":"text","caption":"small caption line","text":"baked every morning","bbox":[300,-200,360,200]}],
 "bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

Pégalo como prompt: la imagen sigue las cajas. Imagen a imagen y las LoRAs funcionan como con otros modelos (ComfyUI
asigna las capas de una LoRA a los archivos fusionados del modelo).

### Diseño y texto (Ming-Image)

Ming-Image 0.2 Design (inclusionAI, MIT) está hecho para diseño: carteles, imágenes de producto, bocetos de interfaz y
texto en imágenes. Pon cada palabra que deba aparecer entre comillas y di qué es (titular, subtítulo, botón) y cómo se
ve. Funciona con ComfyUI y los ajustes del fabricante, 12 pasos y guidance 1 (así que sin prompt negativo), a 1024 px en
Macs con 16 o 24 GB y a 2048 px desde 32 GB. En un Mac mini M4 con 16 GB una imagen a 1024 px tarda unos 7 minutos
(unos 21,5 s por paso); allí su codificador de texto (12,8 GB) puede usar el swap mientras lee un prompt nuevo, lo que
la tarjeta muestra con un **!** naranja y el trabajo anota. El mismo prompt otra vez va más rápido. Imagen a imagen
funciona: con fuerza 0,5 conserva la composición de la foto y cambia la luz y la estación, con 0,8 pinta una escena
nueva con la misma composición. Para Ming-Image no se ofrecen LoRAs: sus LoRAs no se distinguen de las de Z-Image.

Una parte de imagen que importes tú (un archivo GGUF, el archivo bf16 o int8 de Comfy-Org) se reconoce como Ming-Image y
recibe el codificador de texto y el VAE del repositorio de Comfy-Org. Los archivos de Ming que un VulKara anterior tomó
por Z-Image se reclasifican como Ming-Image en el siguiente inicio: el codificador de texto y el VAE se descargan antes
de su primera imagen, y las partes de Z-Image que el modelo ya no necesita van a la Papelera.
