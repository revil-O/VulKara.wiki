# LoRAs

![LoRAs](images/screenshots/es/lora.jpg)

Una LoRA es un pequeño complemento (normalmente de 20–400 MB) que enseña a un modelo un estilo, un personaje o un objeto.
La página LoRA muestra todas las LoRAs instaladas, ordenadas por familia (SD 1.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2,
FLUX 3, Krea 2 …). Puedes filtrarlas por familia y buscar en sus nombres, palabras clave y categorías.

**El panel de una LoRA:**

- **Nombre**: el lápiz le da a la LoRA un nombre propio dentro de la app; consulta [Nombres en la app](Modelos-es#nombres-en-la-app).
- **Palabras clave**: palabras que activan la LoRA en el prompt. El panel muestra de dónde vienen (*de Civitai*, *de los
  datos de entrenamiento*, *editadas por ti*). Haz clic en una palabra para copiarla; **×** la elimina y **+ añadir**
  añade una.
- **Categoría**: tu propia agrupación, que usa la búsqueda.
- **De su página**: lo que los autores de la LoRA escribieron en Civitai o Hugging Face: descripción, etiquetas, notas
  de la versión, licencia y uso comercial. Se lee una vez, se guarda en caché y se puede actualizar con el botón de la
  flecha.
- **Una versión más nueva**: para una LoRA de Civitai, la página avisa cuando hay versiones más nuevas para la misma base (pregunta a Civitai una vez por sesión); **Instalar** coloca una al lado de la LoRA, con la versión en su nombre.
- **Ajustes recomendados**: intensidad, pasos, guidance, sampler y clip skip, tal como los indican los autores o
  deducidos de sus imágenes de ejemplo.
- **Prompts de sus autores**: prompts de ejemplo. **Probar** los abre en la comparación de intensidades.
- **Cómo usarla**: una breve guía para obtener buenos resultados con esta LoRA.
- **Datos de entrenamiento**: con qué se entrenó la LoRA (resolución, imágenes, épocas, pasos, tasa de aprendizaje) y
  las etiquetas más usadas. Haz clic en una etiqueta para añadirla como palabra clave.

### Comparar intensidades

![Comparar intensidades](images/screenshots/es/lora_compare.jpg)

**Comparar intensidades** (la pestaña de arriba, o el botón del panel de una LoRA) crea la misma imagen con la misma
seed a varias intensidades de la LoRA, por ejemplo `0, 0.5, 1` (0 = sin la LoRA, hasta 8 valores entre −2 y 3). Se
puede comparar al mismo tiempo una **Segunda LoRA** de la misma familia. **Modelo** ofrece los modelos instalados con
los que encaja la LoRA; los pasos, la guidance y el tamaño son los propios del modelo. **Ponerlas en el prompt** añade
las palabras clave, y una seed vacía significa una seed aleatoria para toda la comparación. Así se ve rápidamente qué
intensidad debe tener una LoRA.

Para usar una LoRA, añádela en la sección **LoRAs** de una página de generación y pon su palabra clave en el prompt.

### A qué modelo pertenece una LoRA

Una LoRA solo funciona con el tipo de modelo para el que se entrenó. VulKara lo determina al importar una LoRA:

1. por su **estructura**, los nombres y tamaños de sus capas;
2. donde las capas dejan varias opciones, o no dicen nada, por sus **metadatos** (lo que la herramienta de
   entrenamiento escribió en el archivo);
3. después, por su **origen**: el modelo base que indica Civitai, o el `base_model` de un repositorio de Hugging Face.

Una LoRA que ninguno de estos datos identifica se rechaza con un mensaje; nunca se archiva como SDXL por si acaso. Cuando
una familia tiene modelos de distintos tamaños, también se guarda la subbase: las LoRAs de FLUX.2 [klein] 4B, [klein] 9B
y FLUX.2 [dev] se mantienen separadas (sus capas tienen otros tamaños), igual que las de Wan 5B y 14B. Las páginas de
generación solo ofrecen LoRAs que encajan con el modelo elegido.

Al cargar una LoRA, el motor también cuenta cuántas de sus capas encontraron su sitio en el modelo. Por debajo del 90 %,
la tarea se detiene con un mensaje claro (*The LoRA … does not fit this … model: only 62 % of its layers (…) found their
place*) en lugar de crear una imagen con una LoRA aplicada a medias.

**Qué archivos de LoRA se cargan**: archivos LoRA, LoCon y DoRA en los formatos de los entrenadores habituales: kohya /
OneTrainer, ai-toolkit, diffusers / SimpleTuner y archivos guardados por ComfyUI. Los archivos con nombres que el runtime
no lee por sí mismo se convierten al cargarlos: LoRAs de FLUX.1 y Chroma con los nombres de bloque originales de ComfyUI,
volcados de peft, LoRAs de SDXL de ai-toolkit (`lora_transformer_`), archivos con estilos de nombre mezclados, LoRAs de
Qwen-Image 2.1 de ai-toolkit (su capa MLP fusionada se divide en dos) y LoRAs de Z-Image con los nombres de ComfyUI o de
kohya (su capa de atención fusionada se divide en tres; también con el runtime MLX, que además rechaza una LoRA de Z-Image
por debajo del 90 %). Los archivos LyCORIS **LoKr** y **LoHa** aún no son compatibles con el runtime Diffusers: una LoRA
así detiene la tarea con *LoKr/LoHa LoRAs are not supported yet*.

Las LoRAs de familias que la app aún no puede ejecutar (por ejemplo HiDream, Lumina 2, HunyuanVideo) se muestran en esta
página y en la página Modelos bajo su familia, pero ninguna página de generación las ofrece.

Una vez, en el primer inicio de una versión con mejor detección, VulKara vuelve a comprobar todas las LoRAs y modelos
instalados (necesita el runtime Diffusers y, si no está, lo espera). Se corrige una LoRA archivada en la familia
equivocada o sin su subbase, un checkpoint de Chroma que se había archivado como FLUX.1, o una LoRA de Z-Image cuya
etiqueta todavía dice que ningún modelo puede usarla; cada manifiesto modificado se guarda a su lado como
`lora.json.bak` o `model.json.bak`. Los cambios se enumeran en el registro.

### Integrar LoRAs en un modelo nuevo

**Integrar en un modelo nuevo …** (en la página LoRA, en el resumen de una LoRA y junto a *Comparar intensidades*, y en
la página Entrenamiento cuando una LoRA está lista) crea un modelo propio a partir de un modelo base y una o varias LoRAs
con su intensidad. El modelo nuevo ya no necesita ninguna LoRA, funciona como cualquier otro modelo y aparece en Modelos
con las palabras clave de las LoRAs; al usarlo, estas palabras se ponen en el prompt como lo habrían hecho las LoRAs. Su
tarjeta indica la base y las LoRAs con las que se creó. La base se queda como está.

- El modelo nuevo es tan grande como su base (SD 1.5, unos 2 GB; SDXL, unos 7 GB). Las partes sin cambios de una base
  de diffusers (los codificadores de texto, cuando ninguna LoRA los modifica) se enlazan en lugar de copiarse cuando el
  disco lo permite.
- La integración necesita aproximadamente el tamaño de la base en memoria libre; el modelo cargado se descarga para ello
  y la cola tiene que estar vacía. En un Mac con 16 GB caben SD 1.5 y SDXL; FLUX.2 [klein] 4B (unos 10 GB), solo con
  poco más abierto. Un modelo que no cabe se rechaza antes de cargar nada, indicando la memoria que necesita.
- Los modelos comprimidos (archivos GGUF, FP8, NF4, Q4/Q8) no admiten integrar una LoRA, ni tampoco los modelos de
  ComfyUI: la lista los muestra en gris con el motivo. Importa primero la base sin cuantizar.
- En un M2, integrar una LoRA en SD 1.5 tardó 12 s; el modelo integrado da las mismas imágenes que la base con la LoRA
  (diferencia media de 3,5 sobre 255, redondeo a 16 bits).

**Exportar como un único archivo**: el icono de archivo en la tarjeta de un modelo integrado (y de cualquier modelo
SD 1.x o SDXL con estructura de carpeta) lo escribe como un único checkpoint `.safetensors` con la estructura original,
donde tú elijas. Otras apps (ComfyUI, Automatic1111, Forge) lo cargan como cualquier checkpoint descargado. La cola tiene
que estar vacía; un modelo SDXL necesita para ello unos 7 GB de memoria y de disco.
