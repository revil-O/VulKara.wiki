# Modelos

**Recomendados** empieza con el Mac en el que se ejecuta (por ejemplo *MacBook Pro (13-inch, M2, 2022) · 24 GB*); un
modelo que solo cabe mediante streaming desde el SSD muestra *streaming desde el SSD* con un **!**.

La página Modelos tiene cinco pestañas: **Instalados**, **Recomendados**, **Añadir**, **Radar** y **Actualizaciones**. Las descargas e importaciones se
ejecutan una tras otra y se muestran arriba de la página con su progreso. Los modelos y LoRAs solo se instalan mientras
el disco de modelos tenga al menos 50 GB libres; con menos, la importación se rechaza e indica cuánto queda libre (los
buscadores marcan esas tarjetas y no las instalan). Una descarga que no recibe datos durante 3 minutos se detiene y se
intenta una vez más; si vuelve a atascarse, la importación termina con un aviso para comprobar la conexión a internet
(los archivos ya completos se conservan). Una descarga lenta sigue mientras lleguen datos.

### Instalados

![Modelos instalados](images/screenshots/es/models.jpg)

#### Modelos auxiliares

![Modelos auxiliares](images/screenshots/es/models_helpers.jpg)

**Auxiliares** (o *Todo*, debajo de los modelos y las LoRAs) muestra los modelos pequeños que usan las herramientas de
la app, con un tono propio, cada uno con una imagen de lo que hace: el **filtro de contenido** (desnudos y estimación de
edad), **Restaurar** (LaMa rellena daños, DDColor colorea), la **detección de poses y profundidad** (DWPose, Depth
Anything), los **ControlNets** de cada familia de modelos, **Real-ESRGAN** para Ampliar y las **herramientas de fotos**
de Mejorar. El recuento indica cuántos de ellos hay en este Mac.

- Cada uno se descarga de todos modos cuando se necesita por primera vez; **Descargar** lo obtiene por adelantado (útil
  antes de quedarte sin conexión).
- **Trasladar a la Papelera** libera su espacio; vuelve la próxima vez que se necesite. El filtro de contenido es
  *Necesario*: comprueba cada resultado y no se puede eliminar.
- Cada modelo auxiliar se obtiene en una versión fija y verificada (commit y SHA-256), nunca en una más reciente sin
  revisar; uno que ya se había descargado antes se comprueba una vez.

**Instalados** enumera todo lo que hay en este Mac, agrupado por tipo: **Modelos de imagen**, **Modelos de vídeo** y
**LoRAs**, cada grupo con su propio tono y su recuento. *Todo / Modelos / LoRAs* y la búsqueda acotan la lista. La
tarjeta de un modelo muestra su arquitectura y la memoria que necesita, *necesita unos … GB de RAM (calculado)*: el (i)
de al lado explica que se calcula a partir del modelo con su compresión, más una reserva para macOS y otras apps; la de una LoRA, la familia (y la subbase) para la
que es y sus palabras clave, y una etiqueta *ComfyUI* o *Vídeo* cuando corresponde. Los botones de una tarjeta:

- <img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> (solo modelos): LoRAs para este modelo en Civitai o Hugging Face; consulta [LoRAs para un modelo](#loras-para-un-modelo).
- la flecha abre su página de origen en Hugging Face o Civitai;
- el lápiz le da un nombre propio dentro de la app; consulta [Nombres en la app](#nombres-en-la-app);
- **Mostrar en el Finder** muestra su carpeta, y **Trasladar a la Papelera** lo elimina (se puede recuperar desde la
  Papelera). Un modelo que se añadió como carpeta usada donde está solo se desvincula; sus archivos se quedan donde están.

### Modelos copiados de otro Mac

Una importación se decide para el Mac en el que se hace: el plan de memoria, si un archivo FP8 se guarda como GGUF de
8 bits, las copias comprimidas que se conservan para más adelante. Una carpeta de modelo copiada de otro Mac (por ejemplo,
importada en un Mac con 24 GB y copiada a uno con 16 GB) no se importó aquí, así que aquí no funciona: su tarjeta dice
*Importado en otro Mac* con un **!** que indica qué Mac (por su memoria), y una tarea, una integración o un entrenamiento
con él se rechaza con el mismo consejo. Dos botones en su tarjeta:

- **Importar de nuevo** traslada la copia a la Papelera y vuelve a importar el modelo en este Mac desde su origen, con el
  mismo nombre: el archivo de este Mac (si sigue en el mismo sitio), el repositorio de Hugging Face o la página de
  Civitai. Primero se comprueba; un modelo que no se puede importar aquí (demasiado grande para este Mac) se deja como
  está.
- **Eliminar** lo traslada a la Papelera.

Sin su archivo original (un archivo que no está en este Mac, un modelo integrado) solo queda **Eliminar**: elimínalo e
importa el modelo desde su archivo en **Añadir**. Cada importación anota en `model.json` el Mac en el que se hizo
(`imported_on`: un id derivado del Mac, no su número de serie ni su UUID, y su memoria); las importaciones más antiguas
se identifican por la memoria para la que se hizo su plan.

**Modelos incompletos.** Un modelo cuya carpeta no tiene archivos de pesos (una importación cancelada o archivos borrados) lleva en su tarjeta *Incompleto – importar de nuevo o eliminar* con un **!** que indica el motivo; un trabajo, un horneado o un entrenamiento con él se rechaza con una frase clara en lugar de un error del motor. **Importar de nuevo** y **Eliminar** funcionan como se describe arriba; sin un origen conocido solo hay **Eliminar**. Un modelo cuyos archivos están en una unidad no conectada no se marca.

**Memoria justa.** Qwen-Image 2.1 (Diffusers) lleva en un Mac de 16 GB la etiqueta *Memoria justa*: su plan de memoria incluye el pico al leer un prompt nuevo (medido unos 12,3 GB, [Mediciones](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md) 7do), algo más de lo que el plan deja libre. El **!** lo explica, también la conversión única a 8 bits en el primer inicio, que usa el swap. Con 24 GB la etiqueta es calculada, no medida. Los modelos importados antes la reciben con la comprobación única de la biblioteca en el primer inicio de esta versión.

### Familias de modelos

| Familia | Runtime | Notas | Modelo / imágenes uso comercial |
| --- | --- | --- | --- |
| Stable Diffusion 1.5, 2.x | Diffusers | también checkpoints de inpainting | sí / sí (Open RAIL, restricciones de uso) |
| SDXL, incl. Turbo, Pony, Illustrious, NoobAI | Diffusers | las LoRAs de Pony, Illustrious y NoobAI se distinguen de las de SDXL normal; también checkpoints de inpainting (9 canales); un archivo de checkpoint se convierte una vez en una carpeta de Diffusers (al importarlo; uno importado antes, al cargarlo por primera vez), que al cargar necesita menos swap con 16 GB | sí / sí (Open RAIL++) |
| Stable Diffusion 3.5 Medium / Large | Diffusers | | con condiciones (menos de 1 millón de USD de ingresos) |
| FLUX.1 [schnell] / [dev] | Diffusers o MLX | también archivos GGUF | schnell sí / sí; dev no / sí |
| Chroma (Chroma1-HD, -Base, -Flash, fine-tunes) | Diffusers | guidance real con prompt negativo (dos pasadas por paso, así que más lento que FLUX.1; Chroma1-Flash necesita 12 pasos y nada de guidance: unos 7 minutos por imagen a 1024 px en un M2 con 24 GB en lugar de unos 52); se calcula en float16 en M1/M2, aprox. un 40 % más rápido que bfloat16; safetensors y GGUF; los archivos únicos toman el T5 y el VAE de FLUX.1 | sí / sí (Apache 2.0) |
| FLUX.2 [klein] 4B / 9B, FLUX.2 [dev] | Diffusers; [klein] también MLX; [klein] 4B también como paquete MLX listo en 4 bits (texto a imagen) | imagen a imagen toma la imagen como referencia; LoRAs separadas por tamaño | 4B sí / sí; 9B y [dev] no / sí |
| Qwen-Image (y su actualización 2512) | Diffusers | archivos GGUF o el repositorio; guidance real | sí / sí (Apache 2.0) |
| Qwen-Image 2.1 | Diffusers (diffusers 0.41, Ajustes → Runtimes → Actualizar); una importación propia también MLX desde 36 GB (texto a imagen; calculado, no medido) | archivos GGUF o el repositorio; genera y edita | no / no (Qwen Research License) |
| Z-Image (Z-Image-Turbo, Z-Image Base, fine-tunes) | Diffusers; el repositorio también MLX (texto a imagen); Z-Image Turbo también como paquete MLX listo en 4 bits (texto a imagen) | Turbo: 9 pasos sin guidance; Base: unos 30 pasos con guidance 3–5 y un prompt negativo (lo indica el nombre o el modelo base de Civitai; una guidance de hasta 1 equivale a desactivada); safetensors (también FP8) y GGUF, los archivos únicos reciben el codificador de texto Qwen3 y el VAE del repositorio Turbo o Base; imagen a imagen e inpainting con Diffusers. Probado en un M2 con 24 GB: Turbo unos 5½ minutos por imagen a 1024 px con MLX (8 bits), 6½ con Diffusers; Base unos 33 minutos con 30 pasos y guidance (MLX); LoRAs con nombres de kohya y ComfyUI en ambos runtimes | sí / sí (Apache 2.0) |
| Krea 2 | MLX | | con condiciones (menos de 1 millón de USD de ingresos, filtro de contenido obligatorio) |
| FLUX 3 Image Klein (destilado, Base) | MLX (flux3-mlx) | el repositorio de Black Forest Labs (18,9 GB de descarga, unos 19 GB de RAM) o los repositorios MLX de VisualInference en 6 bits (8,4 GB, funciona en Macs de 16 GB) y 8 bits (9,6 GB); destilado: 16 pasos sin guía, Base: 50 pasos con guía 3,5; imagen a imagen toma la imagen como referencia; LoRAs con los nombres de Black Forest Labs, diffusers y kohya; unos 6 minutos por imagen a 1024 px en un M2 con 24 GB | no / con condiciones (menos de 5 millones de USD de ingresos, filtro de contenido e indicación de IA) |
| Ideogram 4 | MLX | rechaza los desnudos por sí mismo | no / no |
| Anima | ComfyUI | | no / sí |
| Lumina 2 (NetaYume, Neta Lumina) | ComfyUI | el prompt de sistema que espera el modelo se añade solo delante del prompt (los fine-tunes de anime usan el suyo); unos 30 s por paso a 1024 px en un M2 con 24 GB | sí / sí (Apache 2.0) |
| ERNIE-Image (Turbo, SFT) | MLX | fuerte con texto en imágenes, pósteres y cómics; Turbo 8 pasos sin guidance, unos 6 minutos por imagen a 1024 px (4 bits) en un M2 con 24 GB; su propio mejorador de prompts bajo demanda (opción Mejorador de prompts junto a Generar, 7,7 GB descargados una vez); texto a imagen | sí / sí (Apache 2.0) |
| Fibo 2.0 Edit Turbo (también Dev) | ComfyUI; MLX (8 bits) | el modelo de 8B de Bria AI; Qwen3-VL 4B lee el prompt y la imagen (8 bits, en la CPU), el transformer en 8 bits, calculado en float16; edita una imagen siguiendo una instrucción (Imagen a imagen), solo dentro de una máscara (Inpainting, AI Canvas) y pinta imágenes nuevas, 4 pasos sin guidance (Dev: 50 pasos, guidance 5, dos pasadas por paso: cerca de una hora por imagen nueva y dos por edición): unos 6 minutos por edición y 3 por imagen nueva a 1024 px en un M2 con 24 GB; una edición necesita unos 14,5 GB, así que no es para Macs con 16 GB; allí funciona la versión MLX (archivos de 8 bits de mflux-community: unos 11 GB, el codificador de texto solo para el prompt, unos 7 minutos por edición); hasta cuatro imágenes juntas (Más imágenes), LoRAs en el formato de diffusers o de ComfyUI (cada runtime recibe el suyo, convertido una vez) | no / no (CC BY-NC 4.0) |
| MOSS-Image (también la versión de 8 pasos con DMD) | ComfyUI | texto en imágenes (inglés y chino), pósteres y composiciones; Qwen 3.5 9B lee el prompt (4 bits, en la CPU), el transformer en 8 bits, calculado en float16 (tamaños hasta 2048 px); los ajustes del fabricante: 50 pasos, guidance 3, capa 22 omitida en la rama negativa, unos 48 s por paso a 1024 px en un M2 con 24 GB (40 minutos por imagen); la versión de 8 pasos sin guidance unos 4½ minutos; como mucho 8,4 GB en 16 GB; texto a imagen, imagen a imagen y LoRAs; composiciones como JSON (capítulo 3) | sí / sí (Apache 2.0) |
| Ming-Image 0.2 Design | ComfyUI | el modelo 6B de inclusionAI para diseño, carteles y texto en imágenes; Ling-mini-2.0 lee el prompt (W4A8, 12,8 GB), la parte de imagen en 8 bits (los archivos de Comfy-Org; una parte de imagen que importes tú, también GGUF, recibe el mismo codificador de texto y VAE); los ajustes del fabricante: 12 pasos, guidance 1, Euler; 1024 px con 16 y 24 GB, 2048 px desde 32 GB; unos 21,5 s por paso a 1024 px en un Mac mini M4 con 16 GB (unos 7 minutos por imagen), donde el codificador de texto puede usar el swap; texto a imagen e imagen a imagen, sin LoRAs | sí / sí (MIT) |
| AuraFlow, Pony V7 | ComfyUI; el repositorio Diffusers | en ComfyUI el transformer como GGUF (Q8_0 / Q4_0 de Pony); los prompts se rellenan hasta 768 tokens como en el workflow de Pony; unos 50 s por paso a 1024 px en un M2 con 24 GB; los repositorios (fal/AuraFlow-v0.3, purplesmartai/pony-v7-base) en Diffusers, allí en 8 bits con 16 GB; los LoRA para ComfyUI funcionan en ambos | con condiciones (Pony License) |
| Wan 2.2 5B / 14B (vídeo) | ComfyUI | a partir de una imagen inicial | sí / sí (Apache 2.0) |
| LTX-2.3 (vídeo con sonido) | MLX (ltx-2-mlx) | los archivos MLX de 4 bits de dgrauet (20,5 GB) y Gemma 3 12B como modelo auxiliar (8,1 GB); a partir del prompt o de una imagen inicial, 1–5 s a 24 fps, destilado a 8 + 3 pasos; unos 5 minutos para 2 s y 10 para 5 s a 896 × 512 en un Mac mini M4 con 16 GB, como mucho 9,6 GB | con condiciones (menos de 10 millones de dólares de ingresos) |
| LTX-2.5 (vídeo con sonido) | MLX (ltx-2-mlx) | el paquete MLX de 4 bits de dgrauet (30,2 GB, de acceso restringido: aceptar la licencia en Hugging Face, token de acceso), con el codificador de texto Gemma 4 dentro; a partir del prompt o de una imagen inicial, 1–20 s o Automática, 24 o 30 fps, hasta 720p, destilado a 8 + 3 pasos; unos 5 minutos para 2 s, 8–10 para 5 s y 35–52 para 20 s (768 × 512 a 704 × 704) en un Mac mini M4 con 16 GB, como mucho 9,7 GB | con condiciones (LTX-2.x Community License, menos de 10 millones de dólares de ingresos) |

La página Licencias contiene las condiciones completas. *Runtime preferido* en Ajustes decide entre Diffusers y MLX
cuando ambos pueden ejecutar un modelo.

### Nombres en la app

El lápiz de una tarjeta (y del panel de LoRA) le da a un modelo o a una LoRA un nombre propio, por ejemplo
*Juggernaut XL – photos* para `JuggernautXL_v7_f8_SDXL`. Solo la app usa este nombre: en las listas de modelos, la barra
de tareas, el historial y la vista grande. La carpeta y sus archivos conservan sus nombres, así que las tareas, el
historial y *Usar estos ajustes* siguen encontrando el modelo. La tarjeta muestra el nombre de la carpeta debajo del
nuevo, y la búsqueda encuentra ambos nombres. Deja el campo vacío y guarda para recuperar el nombre de la carpeta. El
nombre se guarda como `display_name` en el `model.json` del modelo (`lora.json` para las LoRAs), así que no se pierde al
volver a instalar la app.

### LoRAs para un modelo

![LoRAs para un modelo](images/screenshots/es/lora_finder.jpg)

<img src="images/icons/layers.svg" width="14" height="14" alt="LoRAs"> en la tarjeta de un modelo enumera las LoRAs hechas para ese modelo en Civitai o Hugging Face, las más
descargadas primero. **Buscar LoRAs**, encima de las tarjetas, hace lo mismo sin elegir antes un modelo. La lista sigue
la base del modelo: un checkpoint Pony o Illustrious recibe LoRAs de Pony o Illustrious (según lo que Civitai dice del
checkpoint, o según su nombre), un modelo FLUX.1 [dev] recibe LoRAs de FLUX.1 [dev], un modelo FLUX.2 [klein] 9B recibe
LoRAs de [klein] 9B. El menú junto al selector de origen elige otra base, y el campo de búsqueda (Retorno) acota la
lista.

Cada tarjeta muestra una vista previa, los autores, la base, las descargas, los me gusta, las palabras clave, el tamaño y
una línea sobre la licencia. **Instalar** pone la LoRA en las descargas de arriba de la página; después aparece en LoRAs
y en la página LoRA. Para un repositorio de Hugging Face con varios archivos, el menú de la tarjeta elige el archivo. Para una LoRA o un modelo de Civitai con varias versiones, el menú **Versión** elige una (nombre, base, fecha; *para otra base*, *instalada*); la imagen, las palabras clave y el tamaño la siguen. Una segunda versión de algo instalado se coloca al lado, con la versión en su nombre.
Algunas LoRAs necesitan un token de acceso o una licencia aceptada en su página; la tarjeta lo indica. La flecha abre la
página de la LoRA en el navegador.

Mientras no se permitan desnudos (Ajustes → Contenido), se omiten las LoRAs e imágenes para adultos: las que Civitai
marca como para adultos o etiqueta o nombra así, y los repositorios de Hugging Face etiquetados *not-for-all-audiences*.
Con los desnudos permitidos, las vistas previas marcadas como para adultos se difuminan hasta que se hace clic en ellas.
Las listas se leen de las páginas públicas de ambos sitios sin token y se conservan diez minutos; una búsqueda no envía
nada más que la base y las palabras buscadas.

### Buscar modelos

![Buscar modelos](images/screenshots/es/model_finder.jpg)

**Buscar modelos** sobre las tarjetas busca en Civitai o Hugging Face modelos completos hechos a partir de un modelo
base: checkpoints en Civitai, fine-tunes en Hugging Face (un repositorio con la estructura de diffusers se toma
entero; si no, el archivo de checkpoint de su nivel superior; el menú de la tarjeta elige otro archivo). El menú
junto al selector de fuente elige la base, ordenada en los grupos de modelos principales (Stable Diffusion, SDXL,
FLUX, Qwen-Image, Z-Image, Krea · Ideogram · ERNIE, Anima · Lumina · Pony V7, Wan); la lista de LoRAs usa los mismos grupos. *Todos los modelos base*, la primera entrada y donde empieza *Buscar modelos*, busca en todo Civitai o Hugging Face sin base; las palabras de búsqueda acotan. Se omiten los
ControlNets, IP-Adapters, upscalers y LoRAs que Hugging Face también lista como fine-tunes. *Formatos de archivo* sobre las tarjetas explica qué significan en un Mac bf16, fp8, GGUF, fp32, NF4 y
similares, y cómo los trata la importación.

Las tarjetas son las mismas que para las LoRAs: vista previa, autores, base, descargas, me gusta, tamaño y licencia.
La comprobación de la importación se ejecuta
para cada tarjeta y añade la memoria que necesita el modelo; un modelo demasiado grande para la memoria de este Mac
va marcado con *streaming desde el SSD* (la **!** naranja lo explica): se ejecuta en streaming desde el SSD, más
lento, con calidad completa. **Instalar** pone el modelo en las descargas de arriba. El contenido para adultos se trata como en las
LoRAs.

### Recomendados

![Modelos recomendados](images/screenshots/es/models_recommended.jpg)

**Recomendados** enumera modelos probados, con el Mac más pequeño en el que caben (*Mac desde … GB de RAM*; en algunos paquetes, el más pequeño en el que se probaron)
comparado con la memoria de este Mac, y su tamaño de descarga. Un modelo que necesita más memoria de la que tiene el Mac se marca así:

| Grupo | Modelos |
| --- | --- |
| **Modelos base** | Stable Diffusion 1.5 (+ Inpainting), SD 2.1, SDXL 1.0 (+ Inpainting), SDXL Turbo, SD 3.5 Medium / Large, FLUX.1 schnell (4/8 bits), Chroma1-Flash (rápido), Z-Image-Turbo, ERNIE-Image-Turbo, MOSS-Image, Ming-Image 0.2 Design, Fibo 2.0 Edit Turbo, FLUX.2 [klein] 4B / 9B, FLUX.2 [klein] 4B (MLX, 4 bit), Z-Image Turbo (MLX, 4 bit), LTX-2.3 / LTX-2.5 (vídeo) |
| **Modelos de la comunidad** | GonzaLomo Chroma, DreamShaper 8, Realistic Vision 5.1, Counterfeit, DreamShaper XL Turbo, Juggernaut XL v9, RealVisXL V5.0, Animagine XL 4.0, NoobAI-XL 1.1, JANKU Illustrious XL, Anima Turbo, NetaYume Lumina v4, MOSS-Image 8-step (DMD) … |
| **Modelos explícitos** | solo aparecen cuando los desnudos están permitidos en Ajustes |

Algunos modelos necesitan un token de acceso (Ajustes → Tokens de acceso) o una licencia aceptada en su página de Hugging
Face. La fila lo indica y enlaza a la página. Aceptar la licencia depende de ti; la app nunca lo hace por ti.

**Paquetes MLX en 4 bits**: *FLUX.2 [klein] 4B (MLX, 4 bit)* y *Z-Image Turbo (MLX, 4 bit)* son paquetes listos en 4
bits de mflux-community (Apache 2.0) para el runtime MLX. Descargan 4,6 y 5,9 GB en lugar de los modelos completos, en
el Mac no se convierte nada y caben en un Mac de 16 GB. Solo crean imágenes a partir de texto, como dicen la etiqueta
*Solo texto a imagen (MLX)* y su **ⓘ** en la tarjeta: Imagen a imagen, Inpainting y el Lienzo IA no los ofrecen, y un
trabajo con una imagen de partida, una máscara, referencias o una imagen de control se detiene con un aviso. Para eso,
instala el modelo completo junto al paquete. Los Mac con Intel no los muestran. En un Mac mini M4 con 16 GB
(MEASUREMENTS 7dk), klein 4B se instaló en unos 50 s y creó una imagen de 1024 px en 49 s (la primera 62 s, con la
carga), con 7,0 GB como máximo; Z-Image Turbo se instaló en unos 55 s y necesitó 145 s por imagen (la primera 155 s),
8,3 GB como máximo. Por paso son tan rápidos como los modelos completos con MLX; lo que ahorran es el primer inicio:
la primera imagen de Z-Image Turbo llegó 70 s antes que desde el repositorio completo de 16 bits.

### Añadir

![Añadir un modelo](images/screenshots/es/models_add.jpg)

**Añadir** importa un modelo o una LoRA que no está en la lista:

| Origen | Entrada |
| --- | --- |
| **Hugging Face** | repositorio, p. ej. `stabilityai/sdxl-turbo`, opcionalmente uno de sus archivos (`.safetensors`, `.gguf`) |
| **Civitai** | la URL de la página del modelo (con `modelVersionId` para una versión concreta); archivos `.safetensors` y `.gguf` |
| **Archivo** | un archivo `.safetensors`, `.gguf` o `.ckpt` del Mac |
| **Carpeta** | una carpeta de modelo con estructura de Diffusers, o una carpeta de modelo de esta app. Se usa donde está y no se copia. |

**Comprobar** muestra, antes de descargar nada, qué es el modelo (modelo o LoRA, arquitectura), el tamaño de descarga,
cuánta memoria necesita, si se comprimirá, si primero hay que aceptar su licencia, y las palabras clave de una LoRA. Un
repositorio de Hugging Face sin un modelo completo (sin estructura de Diffusers, solo archivos únicos como
cuantizaciones GGUF) responde con la lista de sus archivos de modelo y sus tamaños; un clic en un archivo comprueba ese.
**Descargar** (Hugging Face, Civitai) o **Importar** (archivo, carpeta) lo inicia después; el campo de nombre y el menú
de compresión de al lado son opcionales.

Qwen-Image 2.1 aparece marcado como *Solo investigación* al comprobarlo y en su tarjeta; el **!** de al lado dice que
su licencia (Qwen Research License) solo permite investigación y evaluación: ni el modelo ni sus imágenes pueden
usarse con fines comerciales. Las descargas de Hugging Face no usan Xet, la transferencia más nueva de Hugging Face:
con ella una descarga se quedó parada 26 minutos en el Mac mini; sin ella los dos paquetes MLX (9,8 GB) llegaron en
2:14 min (MEASUREMENTS 7dk).

Con un enlace de Civitai, la comprobación también muestra las versiones del modelo: el menú comprueba otra, y las versiones que este Mac no puede ejecutar aparecen en gris con el motivo.

**Desde una página de Hugging Face**: un enlace `vulkara://import/hf?repo=propietario/nombre` (desde 0.11.0, p. ej.
«Use this model» en Hugging Face cuando VulKara aparezca allí) abre Añadir con el repositorio ya escrito; solo se
comprueba cuando pulsas Comprobar y solo se descarga cuando pulsas Descargar. Si el formulario ya tiene otra entrada,
VulKara pregunta antes de sustituirla; mientras hay una importación en curso, el enlace no se aplica (un aviso lo
indica). Cualquier otro enlace se ignora.

Qué ocurre al importar:

- **Nombres**: sin un nombre propio, una importación de archivo recibe el nombre del archivo, que a menudo indica la
  variante (`flux1-schnell-Q4_K_S`). Un archivo con un nombre genérico (`model.safetensors`,
  `pytorch_lora_weights.safetensors`, `adapter_model.safetensors` …) recibe en su lugar el nombre de su repositorio de
  Hugging Face.
- **Archivos que ya están**: los codificadores de texto, los VAE y otras partes que ya tiene otro modelo instalado (el
  mismo archivo, el mismo tamaño) se enlazan o se copian desde allí en lugar de volver a descargarse. Un checkpoint de
  Chroma de un solo archivo, por ejemplo, toma el codificador de texto T5 y el VAE de FLUX.1.
- **Planificación de memoria**: el importador calcula cuánta memoria necesita el modelo como máximo (*necesita unos … GB de RAM* en su
  tarjeta) y la compara con la memoria de este Mac menos la reserva (Ajustes → *Memoria reservada para otras apps*).
  Cuando no cabe, la **compresión** guarda las partes grandes en 8 o 4 bits; cuando ni siquiera eso basta y el modelo lo
  permite, el modelo se marca para streaming desde el SSD (ver abajo). Un modelo que sigue sin caber se marca con
  *Necesita más memoria de la que tiene este Mac*, e **Importar de todos modos** lo importa igualmente.
- **Por etapas**: antes del streaming, un modelo que no cabe junto a su codificador de texto se ejecuta por etapas:
  un prompt nuevo se codifica solo con el codificador de texto (el modelo no está en memoria mientras tanto) y después
  se carga el modelo en 8 bits y hace la imagen. Un prompt de la caché de prompts no necesita ninguno de los dos pasos.
  Así se ejecuta Qwen-Image 2.1 en un Mac de 16 GB: más o menos igual de rápido que en streaming de 16 bits (1830 s en
  lugar de 1700–1860 s a 1024 px y 40 pasos), con menos memoria y sin leer unos 380 GB del SSD por imagen. *Siempre* en
  Ajustes → Motor → *Cargar modelos grandes por partes desde el SSD* hace streaming en 16 bits en su lugar.
- **En 4 bits**: antes del streaming, un modelo que no cabe ni en 16 ni en 8 bits mantiene su denoiser en memoria en
  4 bits (comprimido una vez en un proceso propio y guardado; la primera imagen tarda unos minutos más). En el Mac mini
  de 16 GB, FLUX.1 dev a 768 px tardó 18,9 s por paso en lugar de 34,4 s con streaming y FLUX.2 [klein] 9B 17,0 en
  lugar de 22,3 s, sin leer del SSD; a 1024 px los dos igual de rápidos que con streaming. *Siempre* usa el streaming
  en 16 bits en su lugar.
- **Streaming desde el SSD**: un modelo de 16 bits que no cabe en la memoria puede ejecutarse de todos modos: su
  denoiser se escribe una vez, bloque a bloque, en la *Caché del streaming desde el SSD* (aprox. el doble del tamaño del
  modelo, en la carpeta del modelo o en la carpeta fijada en Ajustes), y mientras se crea una imagen cada bloque se carga
  justo antes de ejecutarse. Es lento, porque cada paso lee todo el denoiser desde el SSD, pero funciona donde no cabe
  nada más. Un SSD interno rápido es mucho más rápido que un disco externo. Cuando el codificador de texto por sí solo no
  deja sitio (Qwen-Image 2.1 en un Mac con 16 GB), se comprime una vez (a 8 bits; a 4 bits solo donde ni eso cabe) y se guarda en caché; por eso la primera
  imagen tarda varios minutos más. En un Mac de 16 GB el pico de memoria de Qwen-Image 2.1 (medido: unos 12,3 GB a 768²) se da al codificar un prompt nuevo, cuando se carga el codificador de texto de 8 bits, no al generar la imagen (unos 10,7 GB); la compresión única carga los pesos de 16 bits en un proceso aparte y puede usar el swap durante un rato. Lo que el codificador de texto saca de un prompt se guarda en el disco (`prompt_cache` en la carpeta de datos de VulKara, hasta 2 GB, los menos usados se borran primero): el mismo prompt, también tras reiniciar, ya no necesita el codificador de texto. Los archivos GGUF (y los FP8, que se convierten en GGUF al importarlos) también se
  transmiten: la primera vez, el archivo se desempaqueta en la caché de streaming, lo que tarda unos minutos y ocupa
  tanto espacio en disco como el modelo de 16 bits.
- **MLX cede el paso a Diffusers**: el runtime MLX no puede hacer streaming. Cuando tiene muy poca memoria para un modelo
  FLUX.1, FLUX.2 [klein] o Z-Image (p. ej. FLUX.1 [dev] en un Mac con 16 GB), la tarea continúa con Diffusers, que lo
  transmite desde el SSD; las tareas posteriores con ese modelo van allí directamente. El mosaico de la tarea lo indica
  mientras se ejecuta, sus imágenes llevan un **ⓘ** que lo muestra al pasar el puntero por encima, y la vista grande y el
  historial lo muestran como *Nota*. Krea 2, que solo ejecuta MLX, libera su codificador de texto tras leer el prompt en
  un Mac pequeño: cabe en 16 GB, y un prompt nuevo vuelve a cargar el modelo. Eso tarda unos 12 segundos, ya que el
  modelo de 4 bits se guarda una vez a su lado (`mlx_q4` en la carpeta del modelo, unos 9 GB) en el primer inicio, si hay
  espacio en el disco. Z-Image, ERNIE-Image y FLUX.2 [klein] con MLX se guardan igual en su primer inicio (`mlx_q8` o
  `mlx_q4`; Z-Image Turbo de 8 bits unos 10 GB, klein 4B 4,3 GB): los inicios siguientes solo leen eso (Z-Image Turbo
  en un Mac mini M4: 10 en lugar de 30 GB, la primera imagen 188 en lugar de 214 segundos).
  Un Qwen-Image 2.1 importado por ti funciona con MLX solo donde cabe: desde 36 GB, en 4 bits, liberando su
  codificador de texto después del prompt (unos 26,5 GB como máximo con los 3 GB que necesita de forma medible por
  encima del plan; calculado, no medido). Con 16, 24 y 32 GB sigue con
  Diffusers como hasta ahora, y el trabajo dice *Demasiado grande para MLX en este Mac: se continúa con Diffusers*; en
  un Mac mini M4 con 16 GB una imagen de 768 px con 8 pasos tardó allí 6:41 min (MEASUREMENTS 7dk). Con MLX crea
  imágenes a partir de texto; las ediciones con una imagen siguen con Diffusers. Un LoRA que MLX no puede aplicar
  también envía el trabajo a Diffusers (*MLX no puede aplicar este LoRA: se continúa con Diffusers*).

  ![Nota en el historial: creada con Diffusers en lugar de MLX](images/screenshots/es/history_note.jpg)

### Radar

![Radar de modelos](images/screenshots/es/models_radar.jpg)

**Radar** muestra modelos de imagen recién publicados y dice de cada uno qué haría VulKara con él. Está desactivado
hasta que lo actives (**Activar** en la pestaña, o Ajustes → Privacidad). Entonces busca una vez por semana, unos
segundos después del inicio y nunca mientras se generan imágenes; **Buscar ahora** pregunta en el acto. Solo lee
listas públicas:

- **Hugging Face**: los modelos de texto a imagen más nuevos y los que son tendencia, en formato diffusers, de archivo
  único, GGUF o MLX. Las LoRAs y los adaptadores quedan fuera; los ajustes finos y las cuantizaciones de un modelo se
  cuentan en él (*3 derivados*) en lugar de aparecer uno a uno.
- **Comfy-Org** en Hugging Face: sus repositorios con un modelo de difusión.
- **mflux**: los modelos nuevos de sus notas de versión en GitHub.
- **Civitai**: checkpoints sobre un modelo base que VulKara aún no conoce (una tarjeta por base, sin mezclas de
  familias conocidas; sin contenido para adultos si los desnudos no están permitidos en Ajustes).

La pestaña empieza con una tarjeta explicativa: qué es el radar, los tres pasos (*Ver*, *Comprobar*, *Importar*),
cuándo buscó por última vez, **Buscar ahora** y una leyenda de todas las etapas. Debajo, cada modelo tiene **una sola
entrada**, aunque esté en varios sitios (en el autor, en Comfy-Org, en mflux o en Civitai; las copias de otras cuentas
solo se cuentan, no se listan). Una entrada muestra el nombre, la etapa, *Instalado* si tienes el modelo, una frase
sobre lo que significa la etapa para ti, una línea de datos (familia, licencia, número de fuentes o copias) y los
botones **Info**, **Comprobar** (donde corresponde) e **Importar…**. Un clic en el nombre también abre la información. **Comprobar** solo aparece en modelos aún no recomendados cuyo repositorio original tiene el formato Diffusers, nunca en copias; en un modelo recomendado, **Importar…** rellena el repositorio recomendado. Las etapas:

| Etapa | Significado |
| --- | --- |
| **Recomendado, medido con 16 GB** | en Recomendados y medido en un Mac con 16 GB |
| **Recomendado, probado con 24 GB** | en Recomendados, probado en un Mac con 24 GB |
| **La familia funciona, este modelo sin probar** | tras **Comprobar**: la importación lo aceptaría; el resultado trae su plan de memoria |
| **El runtime puede, VulKara aún no** | una familia que VulKara aún no ejecuta, o una novedad de Comfy-Org o mflux sin familia de VulKara |
| **No compatible** | tras **Comprobar**: el motivo que dio la importación |
| **Sin comprobar** · familia | las etiquetas o el modelo base nombran una familia; aún no se comprobó nada |
| **Desconocido** | no se reconoce ninguna familia |

Un nombre o una etiqueta solos nunca hacen que un modelo "funcione": como mucho *Sin comprobar*. **Comprobar**
(modelos de Hugging Face con estructura de Diffusers, aún no recomendados) ejecuta la comprobación de la importación
sin descargar nada: lee la lista de archivos y las cabeceras de los archivos del modelo (unas pocas peticiones
pequeñas) y pone *La familia funciona* o *No compatible*; el resultado se guarda. Si la propia comprobación falla (sin
conexión, licencia no aceptada), la entrada muestra el error y conserva su etapa. Las entradas de Civitai no tienen
comprobación (haría falta una descarga).

**Info** abre una ventana propia, como la vista grande de una imagen en el Historial, no una página web: el nombre y la
etapa, *¿Qué significa esto para ti?*, *De qué trata* (un texto corto de la ficha del modelo, leído al abrir la
ventana y guardado después; si falta la sección, no se pudo leer), una tabla de datos, *Dónde está* (cada fuente con
su tipo y nombre, más el número de copias de otras cuentas), *Resultado de la comprobación con VulKara* cuando lo hay,
y los botones **Comprobar**, **Importar…** y **Cerrar**. **Importar…** lleva la ventana principal a Modelos → Añadir
con el nombre del modelo ya escrito; no se descarga nada hasta que inicies allí la importación. **Comprobar** en la
ventana comprueba la entrada de la lista. Un modelo instalado lleva la marca *Instalado*. Las entradas se quedan 60
días. La pestaña muestra cuándo buscó por última vez. Sin conexión se queda la última lista y la pestaña dice que la
última búsqueda no encontró conexión. En un Mac mini M4 la primera búsqueda tardó unos 4 segundos y encontró 59
modelos.

Hasta dónde mira el radar: la lista de modelos nuevos de Hugging Face contiene cada subida de texto a imagen, también LoRAs (unas 60 al día en diciembre de 2026); el radar lee de ella aproximadamente los últimos 8 días, y los archivos GGUF nuevos (pocos LoRAs) de varias semanas. *Recomendado, probado con 24 GB* es verde como *medido con 16 GB*, pero con borde. Si compruebas un modelo en la lista, una ventana de información abierta de él muestra el resultado enseguida.

### Actualizaciones

![Actualizaciones de modelos](images/screenshots/es/models_updates.jpg)

**Actualizaciones** lista los modelos instalados (con el nombre que muestra la app) que tienen una versión más nueva allí de donde vinieron; la pestaña
muestra cuántos. Está activada por defecto (Ajustes → Privacidad) y comprueba una vez al día unos segundos después del
inicio y después de cada importación (entonces solo el modelo nuevo), nunca mientras se generan imágenes o se instala algo; **Comprobar ahora**
pregunta en el acto. La primera vez que abres la pestaña, una nota dice qué se consulta y enlaza el ajuste.

- **Hugging Face**: un modelo solo cuenta como actualizado cuando uno de sus archivos de modelo cambió en el
  repositorio: la importación (desde 0.11.6) guarda la versión del repositorio y las sumas de comprobación de los
  archivos del modelo, y la comprobación las compara. Una descripción cambiada no es una actualización. Las
  importaciones anteriores de un solo archivo comparan la suma que guardaron, salvo si el archivo se convirtió al
  importarlo (un archivo FP8 guardado como GGUF): su suma es la del archivo convertido. Esas importaciones y las de
  carpeta anteriores no tienen nada que comparar y aparecen en *No comprobables*, igual que los modelos de un
  repositorio con acceso restringido que no responde sin token y las páginas eliminadas.
- **Civitai**: una versión más nueva del mismo modelo (SafeTensor o GGUF), también para un archivo importado del disco
  que la búsqueda por suma de comprobación asoció en Civitai.

**Actualizar** importa la versión más nueva como cualquier importación (plan de memoria, compresión, la regla de los
50 GB) con el nombre *Nombre (fecha)*; el modelo antiguo se queda. Cuando esa importación termina, al modelo antiguo ya no se le ofrece esta versión y VulKara pregunta si
quitar el modelo antiguo: Aceptar lo mueve a la Papelera, Cancelar conserva ambos. **Ocultar** oculta esta versión; una
posterior vuelve a aparecer. Las LoRAs tienen su propia comprobación en la página LoRA.
