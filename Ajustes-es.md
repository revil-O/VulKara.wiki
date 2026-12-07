# Ajustes

![Ajustes](images/screenshots/es/settings.jpg)

### Runtimes

| Runtime | Tamaño | Ejecuta |
| --- | --- | --- |
| **Diffusers (Apple GPU)** | ~0,9 GB | SD 1.x/2.x, SDXL, SD 3.5, FLUX.1, Chroma, FLUX.2, Qwen-Image y Qwen-Image 2.1, Z-Image, archivos GGUF y FP8, LoRAs, ControlNet; además el importador, la detección de poses, la restauración de fotos y el filtro de contenido. Qwen-Image 2.1 necesita diffusers 0.41: un runtime instalado antes lo indica y lo obtiene con **Actualizar** |
| **MLX** | ~1 GB | Modelos FLUX y Z-Image (como repositorio, texto a imagen), normalmente más rápido y ligero; Krea 2, Ideogram 4, FLUX 3 Image Klein y Fibo 2.0 para Macs con 16 GB; paquetes listos en 4 bits de FLUX.2 [klein] 4B y Z-Image Turbo (solo texto a imagen); un Qwen-Image 2.1 importado por ti desde 36 GB (calculado, no medido) |
| **ComfyUI** | ~1,5 GB | opcional: Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image, Fibo 2.0, vídeo Wan, ampliación |

Cada runtime es un entorno de Python independiente en la carpeta de los runtimes. **Actualizar** lo vuelve a instalar
con los paquetes con los que se probó esta versión de VulKara: cada paquete en una versión fija, así que una nueva
versión de alguno no puede romperlo; también repara un runtime que recibió un paquete defectuoso. Tras una
actualización de la app, VulKara lo hace por sí sola en el primer inicio si la nueva versión trae otro conjunto.
**Eliminar** borra el runtime; los modelos se quedan donde están.

#### Búsqueda de actualizaciones

Una vez al día (Ajustes → Privacidad, activada por defecto), unos segundos después del inicio y nunca mientras se genera o se instala algo, VulKara pregunta
a pypi.org y GitHub si hay versiones más recientes de la pieza clave de cada runtime instalado: diffusers para
Diffusers, mflux para MLX y el propio ComfyUI para ComfyUI. **Comprobar ahora** pregunta en el acto; el último
resultado se guarda y se muestra al abrir la página.

- *Actualización disponible: diffusers 0.41.0 → 0.42.1*: **Actualizar** instala esa versión. Un pequeño punto en el
  icono de Ajustes indica que hay una.
- *Actualizado (…)*: no hay nada que hacer.
- Una actualización solo llega hasta las versiones con las que se probó esta versión de VulKara. Una versión más
  reciente se menciona (*Ya se ha publicado …; esta versión de VulKara usa …*) y llega con una actualización de la
  app, una vez probada.
- *no se pudo comprobar*: no hay conexión o el servidor no respondió; al runtime no le pasa nada.

No se envía ningún token ni nada sobre tus archivos; solo se leen las listas públicas de versiones.

#### Actualizaciones de la app

Cada 15 minutos, con el mismo ajuste y nunca mientras se crean imágenes (y **Comprobar actualización** en la página Cambios, o **Comprobar actualización…** en el menú de la app y en el de la barra de menús, que abre esa página y comprueba al momento) VulKara pregunta a GitHub por su versión
más reciente. Si hay una más nueva, una tarjeta en la esquina lo indica: **Actualizar y reiniciar** la descarga, la
comprueba (la suma SHA-256 que GitHub indica para el archivo, la versión que contiene, la firma Developer ID de las
versiones de VulKara y Gatekeeper) y la pone en lugar de la app cuando VulKara se cierra; luego se inicia la nueva
versión. **Novedades** abre las notas de la versión, **Más tarde** oculta la tarjeta hasta la siguiente versión.
La barra de título de cada página muestra la versión (*v0.7.9*, un clic abre Cambios) o, si hay una más nueva,
*¡Actualización a la versión … disponible!*: un clic vuelve a mostrar la tarjeta. Si aún
hay algo en marcha (imágenes, descargas, un entrenamiento, la instalación de un runtime, una descripción de imagen o una
exportación de modelo), la tarjeta lo indica y ofrece **Actualizar después** (VulKara se actualiza y se reinicia en
cuanto termine; **No esperar** lo anula; mientras tanto no empieza nada nuevo) o **Detener y actualizar ahora** (pregunta antes; un runtime que se está
instalando termina primero). Solo actualiza una app en una carpeta en la que puede escribir (en
Aplicaciones, no iniciada desde la imagen de disco). ¿Instalada con Homebrew? Funciona igual; `brew upgrade --cask
vulkara` también.

### Carpetas

| Carpeta | Predeterminada | Nota |
| --- | --- | --- |
| Modelos | `~/VulKara/models` | |
| LoRAs | `~/VulKara/loras` | |
| Imágenes y vídeos | `~/VulKara/images` | Los resultados nuevos van aquí; los anteriores se quedan donde están. |
| Historial | carpeta de datos de la app | Una carpeta nueva recibe una copia del historial actual. |
| Modelos auxiliares | `~/VulKara` | ControlNets, detección de poses y de profundidad, filtro de contenido; se descargan la primera vez que hacen falta. |
| Runtimes | carpeta de datos de la app | Tras un cambio, los runtimes se vuelven a instalar en la nueva carpeta. |
| Caché del streaming desde el SSD | en la carpeta de cada modelo | Los bloques de los modelos cargados por partes desde el SSD (aproximadamente el doble del tamaño del modelo). Aquí se crea una carpeta por modelo. En un SSD interno rápido, el streaming es más rápido que en un disco externo. |

Todas las carpetas pueden estar en una unidad externa. **Elegir** abre el diálogo de carpetas de macOS, la única forma
de establecer una carpeta; **Predeterminada** vuelve a la carpeta estándar.

### Motor

- **Runtime preferido**: para modelos que pueden ejecutar tanto Diffusers como MLX. Las opciones son Automático,
  Diffusers y MLX.
- **Compresión de los modelos importados**: Si es necesario, Nunca, 8 bits o 4 bits. Se aplica a las importaciones
  nuevas.
- **Memoria reservada para otras apps**: 0 significa automático (20 %, al menos 4 GB).
- **Cargar modelos grandes por partes desde el SSD**: *Si es necesario* (predeterminado), *Siempre* o *Nunca*. Permite
  ejecutar modelos que no caben en la memoria, a menor velocidad; consulta [streaming desde el SSD](Modelos-es#añadir). Dónde van los
  bloques se establece en Carpetas → *Caché del streaming desde el SSD*.
- **ComfyUI: cargar modelos GGUF por partes desde el SSD**: activado (por defecto). ComfyUI libera el codificador
  de texto de un modelo tras codificar el prompt cuando queda menos memoria de la que los ajustes reservan. Un modelo
  de ComfyUI en GGUF (Wan 2.2 14B) que ni así cabe en la memoria guarda solo una parte en ella y lee el resto de su
  archivo en cada paso. Pony V7 (Q8_0, 1024 px) cabe ahora en 16 GB sin su codificador de texto y se carga entero:
  47 s por paso en lugar de 65 s por partes; en 24 GB 44 s (por partes tardaría 50 s). A los modelos que caben no les
  afecta; los safetensors se leen siempre enteros.
- **Liberar la memoria en reposo**: *Tras 10 min* (predeterminado), 5, 30 o 60 min, o *Nunca*. Si no llega ningún
  trabajo durante ese tiempo, los motores liberan el modelo cargado y la memoria vuelve a los demás programas; la
  siguiente imagen lo carga de nuevo. Medido con Z-Image Turbo (MLX): tras una imagen los motores ocupaban 7,5 GB y,
  liberados, 1,1 GB.
- **Caché de pasos**: *Desactivada* (predeterminado), *Ligera* o *Fuerte*. Los pasos que apenas cambian la imagen
  reutilizan el paso anterior en lugar de calcularse por completo; un modelo en streaming ni siquiera lee esos bloques
  del SSD. FLUX.1 [dev] con 28 pasos: *Ligera* reutiliza unos 5 pasos (aproximadamente 1,2× más rápido, la imagen
  prácticamente igual), *Fuerte* unos 15 (aproximadamente 2× más rápido, la misma imagen con algo menos de detalle fino).
  Funciona con los modelos FLUX.1 en el runtime Diffusers; la caché de diffusers no conoce los bloques de FLUX.2,
  Qwen-Image 2.1 y Z-Image, y SD 1.x, SDXL
  y Chroma se calculan por completo de todos modos, así que para ellos el ajuste no cambia nada (el registro lo indica). Un resultado hecho con pasos
  reutilizados lo indica en su nota (cuántos de cuántos).

![Ajustes → Motor](images/screenshots/es/settings_engine.jpg)

Las carpetas y los ajustes del motor cambiados llegan a los motores antes de la siguiente tarea: entonces se reinician,
así que el siguiente modelo se carga de nuevo.

### Apariencia

**Claro u oscuro**: *Sistema* (el predeterminado) sigue el ajuste de macOS y cambia con él; *Claro* y *Oscuro*
mantienen la app en ese modo. Las ventanas de la vista grande cambian a la vez. La pantalla de inicio sigue oscura en
ambos casos. Las capturas de pantalla de esta guía muestran el modo claro.

**Idioma**: *Sistema* (el predeterminado) toma el primero de inglés, alemán, español y portugués (Brasil, Portugal) en la lista de
idiomas de macOS (Ajustes del Sistema → General → Idioma y región); si no hay ninguno, inglés. También puedes elegir
uno de ellos. La app cambia al instante, en todas las ventanas, sin reiniciar. Los nombres de modelos, LoRAs y
samplers, los prompts, los registros, el informe de problema y los mensajes de error de los motores siguen en inglés.
Los números usan el separador decimal del idioma; con *Sistema*, las fechas siguen la región de macOS.

### Contenido

- **Permitir desnudos en los resultados**: desactivado por defecto. Desactivado, los resultados que muestran desnudos
  no se muestran, y las LoRAs y las imágenes de vista previa para adultos se omiten de las listas. Con independencia de
  este interruptor, el contenido sexual con menores se rechaza siempre. Consulta [Normas de contenido](Normas-de-contenido-es#21-normas-de-contenido).
- **Reproducir un sonido cuando la cola esté terminada**: activado por defecto. Suena cuando toda la cola ha
  terminado, no después de cada tarea.

### Acceso remoto

![Ajustes → Acceso remoto](images/screenshots/es/settings_remote.jpg)

Abre VulKara en un navegador de otro dispositivo de tu red doméstica o conectado por VPN —un móvil, una tableta, otro
ordenador— para ver el estado actual de tus imágenes, introducir e iniciar nuevas ideas cuando estás fuera o ver y
descargar imágenes terminadas en el historial. Solo este Mac hace el cálculo; nada sale a internet.

- **Permitir acceso remoto**: desactivado por defecto. Activado, el Mac sirve las páginas y la línea de debajo indica
  *Activo*.
- **Puerto**: 8787 por defecto. Si está ocupado, se usa el siguiente libre; la dirección muestra el puerto que
  realmente obtuvo.
- **Cifrado (HTTPS)**: activado por defecto. VulKara crea una pequeña autoridad de certificación propia de este Mac y
  con ella el certificado con el que funciona la interfaz web; los enlaces empiezan entonces por https://. Necesario
  para **Compartir** y **Copiar imagen** en el navegador, y el token ya no cruza la red sin cifrar. Desactivado: HTTP
  sin cifrar.
- **Accesible en**: un enlace por cada red en la que está el Mac, con el token de acceso ya incluido. Ábrelo en el
  otro dispositivo; el token se guarda ahí, así que se introduce una sola vez. El icono de copiar a la derecha de un
  enlace lo copia (*Copiar enlace* mientras el puntero está encima), y el **código QR** abre el mismo enlace al
  escanearlo con la cámara de un móvil o una tableta.
- **Certificado para tus dispositivos**: abre este enlace una vez en cada dispositivo e instala el certificado; a
  partir de entonces el navegador abre la interfaz web sin aviso. En un iPhone o iPad actívalo después en Ajustes →
  General → Información → Ajustes de confianza de certificados; en Android instálalo en Ajustes → Seguridad → Cifrado
  y credenciales → Instalar un certificado → Certificado de CA. Hasta entonces el navegador avisa una vez de que la
  página no es de confianza. Si el Mac recibe otra dirección, VulKara crea un certificado nuevo de la misma
  autoridad, así que no hay que instalar nada de nuevo. El certificado solo vale para direcciones de tu red local,
  nunca para otros sitios web.
- **Token de acceso**: una clave aleatoria creada la primera vez que se activa el acceso remoto. **Renovar token**
  crea una nueva al instante: los enlaces antiguos dejan de funcionar y los demás dispositivos necesitan el nuevo
  enlace.

Un navegador muestra solo las páginas para generar y observar: Texto, Imagen, Vídeo, Ilusión, Inpainting, Pose, LoRA,
Modelos, Historial (ver, marcar como favorito, eliminar), Favoritos, Consejos, Cambios. En **Modelos** elige, busca
(*Buscar modelos*, *Buscar LoRAs*) e instala modelos y LoRAs de *Recomendados*, Hugging Face y Civitai; añadir archivos
del Mac, renombrar, exportar y quitar se queda en el Mac, igual que los modelos auxiliares. Las demás páginas que
pertenecen al Mac se quedan ahí (Ajustes, Entrenamiento, Mejorar, Ampliar, Restaurar, Escaneos, Revelar, Lienzo, Hardware, Registros,
Licencias, Acerca de): un navegador no puede cambiar ajustes, instalar runtimes ni acceder a ningún archivo del Mac
aparte de las imágenes que se le muestran. Cada dispositivo conserva su propio idioma, elegido en el navegador; el
idioma del Mac no se toca. En el navegador, **Compartir** abre el menú de compartir del móvil (WhatsApp, Signal,
Telegram, Threema, Mail …) y **Copiar imagen** también está disponible, ambos solo por HTTPS; con HTTPS desactivado
los botones no se muestran.

Con HTTPS desactivado la conexión es HTTP sin cifrar; úsala entonces solo en una red de confianza. Si la URL no se
puede abrir en el dispositivo remoto, permite conexiones entrantes para VulKara en macOS (Ajustes del Sistema → Red →
Cortafuegos).

### Privacidad

![Ajustes → Privacidad](images/screenshots/es/settings_privacy.jpg)

Los prompts, las imágenes y las rutas nunca salen del Mac, y los informes de uso de las bibliotecas (Hugging Face,
diffusers, transformers) están desactivados.

Lo que VulKara descarga de internet, y cuándo: **Hugging Face** y **Civitai** cuando buscas, instalas o actualizas un
modelo, una LoRA o un modelo auxiliar (Civitai también para la búsqueda por suma de comprobación de abajo, si está
activada); **GitHub** para la comprobación de actualizaciones de la app (cada 15 minutos) y de sus entornos (a diario) y para descargas como uv,
ComfyUI y los modelos de caras de Restaurar; **PyPI** cuando se instala o actualiza un entorno. Cada uno de ellos ve la
dirección IP del Mac y lo que se descarga; no se envía ningún prompt, imagen ni ruta, y VulKara no tiene telemetría.

Las páginas de la app solo ven las imágenes de las propias carpetas de VulKara (imágenes, modelos, LoRAs), las imágenes
del historial y las que tú mismo le has dado, elegidas en un diálogo o soltadas sobre un campo. Las demás imágenes del
Mac quedan fuera de su alcance, también para el código que pudiera colarse en una página. Una imagen usada antes sigue
disponible; una que nunca se eligió muestra el mensaje *no se entregó a la app: elígela de nuevo*.

- **Buscar archivos en Civitai por su suma de verificación**: desactivado por defecto. Activado, los modelos y las
  LoRAs sin origen conocido (importados desde el disco) se buscan en Civitai por su SHA-256: sus palabras clave, una
  imagen de vista previa y la licencia en la página Licencias. Solo se envía la suma de verificación, pero le dice a
  Civitai qué archivos hay en este Mac. Desactivado, indica tú mismo la página de ese archivo en la página Licencias.
- **Información de las fotos reveladas** (sin ajuste): toda la información de la cámara, incluida la ubicación GPS, se conserva en las fotos exportadas de Revelar. Si no debe acompañar a la foto, quítala antes de compartirla. Los originales nunca se modifican.
- **Vistas previas de modelos y LoRAs** (sin ajuste): en cada inicio VulKara obtiene las vistas previas que faltan del lugar de donde vino el modelo o la LoRA (Civitai, o Hugging Face: una imagen del repositorio o de su ficha del modelo); no se consulta ningún otro servidor, y una fuente sin imagen no se vuelve a consultar. Las imágenes de las fichas pasan antes por el filtro de contenido.
- **Buscar actualizaciones de la app cada 15 minutos y de los runtimes una vez al día**: activado por defecto; consulta
  [Búsqueda de actualizaciones](#búsqueda-de-actualizaciones). Desactivado, **Comprobar ahora** sigue preguntando cuando quieras.
- **Buscar una vez al día versiones más nuevas de los modelos instalados**: activado por defecto; ver
  [Actualizaciones](Modelos-es#actualizaciones). Pregunta a Hugging Face por el repositorio y a Civitai por el ID de modelo de
  cada modelo instalado desde allí: ven qué modelos tienes, no se envía nada más (ni sumas de comprobación ni nombres
  de archivo). El token de Hugging Face solo se envía cuando un repositorio rechaza la petición sin él.
- **Buscar una vez por semana modelos recién publicados**: desactivado por defecto; ver [Radar](Modelos-es#radar). Lee las
  listas públicas de Hugging Face, Civitai y GitHub (mflux); no se envía nada sobre ti ni sobre tus modelos.
  **Comprobar** en una tarjeta pregunta a Hugging Face por ese modelo.
- **Caché de prompts**: los prompts ya codificados se guardan en este Mac (como máximo 2 GB, primero se van los que
  llevan más tiempo sin usarse), así un prompt usado de nuevo no necesita el codificador de texto, también tras un
  reinicio (Diffusers y los modelos MLX que en Macs pequeños cargan su codificador de texto solo para prompts nuevos).
  La fila muestra su tamaño; **Vaciar** la elimina.

### Tokens de acceso

Tokens para **Hugging Face** (modelos con una licencia que aceptar, como FLUX.1 dev y SD 3.5) y **Civitai**
(descargas que requieren una cuenta). Se guardan cifrados con el llavero de macOS. Un token guardado no se vuelve a
mostrar nunca; solo puede sustituirse o eliminarse. Puedes pegar sin problema un enlace de descarga de Civitai copiado
con `?token=…`: VulKara quita el token antes de usar, mostrar o guardar el enlace.

Todos los ajustes se conservan entre reinicios.
