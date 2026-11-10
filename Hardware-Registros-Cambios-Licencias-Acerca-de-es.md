# Hardware, Registros, Cambios, Licencias, Acerca de

![Hardware](images/screenshots/es/hardware.jpg)

- **Hardware**: este Mac tal como lo ven los motores. El chip con sus núcleos de rendimiento y de eficiencia, la memoria
  unificada y la parte de ella que Metal permite usar a un proceso (el presupuesto de GPU, unas tres cuartas partes),
  los núcleos de GPU, un
  **monitor de recursos** (la memoria que ocupan VulKara y sus motores, la que usa el sistema, la CPU y la GPU según informa su controlador, el swap en el SSD, cada dos segundos),
  las cachés del streaming desde el SSD con el espacio libre en su disco y los **límites de seguridad** de Ajustes →
  Motor: memoria reservada, streaming desde el SSD, caché de pasos, runtime preferido. **Copiar información** lo pone
  todo en el portapapeles, para un informe de error.
  **Benchmark** mide un modelo en este Mac: elige el modelo, un tamaño (el suyo, 512, 768 o 1024 px) y de una a tres
  imágenes, y pulsa **Medir**. Las imágenes pasan por la cola con los pasos, la guía y el sampler del modelo y el mismo
  prompt y la misma semilla para todos los modelos; la primera también carga el modelo. **Prompt nuevo por imagen** añade un número al prompt de cada imagen, para que
  cada una codifique su prompt como lo hace un prompt cambiado; sin esto, las imágenes después de la primera toman el
  prompt codificado de la caché. La tabla muestra los segundos por
  paso, la imagen entera (la primera con la carga), la memoria máxima de VulKara con sus motores (como la cuenta macOS,
  con lo que ocupa la GPU) y del sistema y el swap que
  añadió la imagen (resaltado desde 0,5 GB: faltó memoria y cada paso es más lento), y en una columna propia las
  fases por las que pasó el motor (paso a Diffusers, preparación del streaming desde el SSD, cuantización, carga,
  generación), cada una con su tiempo; un porcentaje que sube queda en una sola línea. *Bits* muestra en qué tamaño
  corrió cada parte del modelo (transformer 8 bits, codificador de texto 4 bits, un tipo GGUF como Q8_0, en streaming
  desde el SSD). Las insignias (i) indican los límites: MLX cuenta la mayor parte de su carga en *Generando*, Diffusers
  solo nombra las partes de su plan de memoria. También aparece lo que hubo que volver a leer mientras se hacía la
  imagen: en *Memoria*, cuánto leyó el Mac de sus discos y de vuelta del swap, y entre las fases el tiempo que los pasos
  esperaron bloques de un modelo en streaming desde el SSD. *Motor como máximo* es el pico propio del motor para la imagen (tal como macOS lo cuenta para sus procesos) junto a lo que esperaba su plan de memoria (*previsto*); más de 0,5 GB por encima del plan se marca. Antes de cada imagen los motores comparan su plan con la memoria libre en ese momento: MLX decodifica la imagen en mosaicos cuando no cabría de una pieza (sin diferencia visible), y una imagen a la que aun así le falta memoria indica en su trabajo cuánta había libre.
  Cada medición es un bloque propio con tamaño y bits, tiempo,
  memoria y fases uno al lado del otro. **Detener** (o Cancelar en la barra de trabajos) detiene todas las imágenes del
  benchmark; las mediciones detenidas salen de la lista, porque no midieron nada completo. **Copiar como tabla** pone las mediciones en el portapapeles como tabla Markdown con el chip
  y su memoria. Cada medición indica la versión de la app y el estado del código con que se compiló (commit, + con
  cambios sin confirmar, hora de compilación), así se distinguen las mediciones de versiones distintas. Las imágenes se
  guardan en el historial.
  **Monitor** (menú de la app VulKara → Monitor, o el icono de VulKara en la barra de menús) abre una ventana pequeña
  con el trabajo en curso: modelo, tamaño, pasos, progreso, segundos por paso, tiempo restante y la memoria de VulKara
  con sus motores (con la parte de la GPU) frente al plan de memoria del propio trabajo, con su máximo y el swap
  añadido. En el Mac donde se hicieron las mediciones (Mac mini M4, 16 GB) compara además el tiempo por imagen y el
  máximo con las cifras medidas del modelo (docs/MEASUREMENTS.md), solo con sus ajustes estándar. Verde está por debajo,
  naranja más de un 10 % por encima, rojo más de un 25 %; entre trabajos no se compara nada. Debajo: CPU y GPU de este
  Mac con los últimos minutos, memoria, swap y la caché de streaming SSD.

  ![Monitor](images/screenshots/es/monitor.jpg)

- **Registros**: lo que informan los motores y los instaladores, cada línea con fecha y hora. Las descargas terminadas
  muestran su tamaño y su velocidad. **Copiar todo** copia las líneas de esta sesión tal como están. Cada inicio de
  VulKara escribe un archivo de registro propio
  (`~/Library/Application Support/VulKara/logs/session-2026-10-11_14-02-37.log`, con la fecha y la hora del inicio); se
  conservan los 10 últimos y los más antiguos se borran en el siguiente inicio. El archivo de una sesión se detiene en
  5 MB con una nota; la página sigue mostrando todas las líneas. El único `vulkara.log` de versiones anteriores se
  divide una vez en archivos de sesión.
- **Cambios**: qué cambió de una versión a otra, de la más reciente a la más antigua; la versión instalada está marcada.
  Los iconos pequeños de la parte inferior de la navegación son, en dos filas, Ajustes, Registros, Cambios, Licencias y
  Acerca de.

  ![Cambios](images/screenshots/es/changelog.jpg)

<table>
<tr>
<td><img src="images/screenshots/es/licenses.jpg" alt="Licencias"></td>
<td><img src="images/screenshots/es/about.jpg" alt="Acerca de"></td>
</tr>
</table>

- **Licencias**: para cada modelo conocido, su licencia y si el modelo y sus imágenes pueden usarse comercialmente
  (*Sí*, *Con condiciones*, *No*), el software de la app y de los runtimes, y la licencia de VulKara.
  **Instalados** lista los modelos y las LoRAs de este Mac. Los modelos de la lista reciben su entrada. Para todos los
  demás, la app lee la licencia de donde proceden: los permisos de los autores en Civitai o la licencia de la model card
  de Hugging Face. Un archivo sin origen conocido se busca en Civitai por su suma de verificación, o por una carpeta con
  el nombre de su repositorio de Hugging Face (`owner_repo_SD1`). Si así no se encuentra nada, **Indicar su página**
  acepta un enlace de Civitai o de Hugging Face. Se añade la licencia del modelo base (por ejemplo, CreativeML Open
  RAIL-M para SD 1.5), y *Modelo* e *Imágenes* muestran la más estricta de las dos. Lo leído se guarda como
  `licence.json` en la carpeta del modelo: va a la Papelera con el modelo y vuelve con él. **Comprobar de nuevo** las
  vuelve a leer todas.
- **Acerca de**: la versión, este Mac por su nombre (por ejemplo, *Mac mini (2024) · Apple M4 · 16 GB*) y macOS, qué se ejecuta dónde, los requisitos de licencia de los modelos y las medidas de contenido descritas
  más abajo.

### Informar de un problema

**Informar de un problema** en la página Registros (también enlazado en *Licencia y soporte* de la página Acerca de)
prepara un registro para un issue de GitHub. Nada sale del Mac a menos que lo publiques tú.

<table>
<tr>
<td width="50%"><img src="images/screenshots/es/report_sessions.jpg" alt="Elegir la sesión"></td>
<td width="50%"><img src="images/screenshots/es/report_log.jpg" alt="El registro, revisado en busca de datos personales"></td>
</tr>
</table>

1. **Elige la sesión** en la que ocurrió el problema. La lista muestra las 10 últimas con el día, la hora del inicio a
   la última línea, el número de líneas, cuántas líneas hablan de un error (*error*, *failed*, *Traceback*) y cuál es
   *Esta sesión*. De entrada se elige la sesión anterior más reciente con errores.
2. **Lee el registro.** **Mostrar registro** lo muestra con los datos personales sustituidos por `****` y un resumen de
   lo ocultado (por ejemplo, *Hidden: 41 paths, 2 tokens, 3 prompts and texts*). Se ocultan: tu nombre de usuario y tu
   carpeta de inicio (que se muestra como `~`), el nombre del Mac, los nombres de tus discos y de tus propias carpetas,
   los nombres de archivo de imágenes y vídeos, los prompts, los prompts negativos, los pies de imagen, las notas, los
   títulos y las descripciones, los tokens de acceso y las claves, las consultas de los enlaces, las direcciones de
   correo electrónico, IP y MAC, y los identificadores. Los nombres de modelos y LoRAs, las propias carpetas de la app
   (`models`, `loras`, `runtimes`, …), las sumas de verificación y los mensajes de error se quedan, porque muestran qué
   falló. Léelo de todos modos antes de publicarlo: un issue es público.
3. **Copiar** pone el registro en el portapapeles con una cabecera breve (versión de VulKara, versión de macOS, el
   modelo de Mac con chip y memoria). **Abrir issue en GitHub** copia lo mismo y abre un issue nuevo de VulKara en el
   navegador, con un título y un texto breve que completar; pega el registro debajo (⌘V). Un issue de GitHub admite
   unos 65.000 caracteres: para un registro más largo, se copian las líneas más recientes para el issue y el diálogo
   indica cuántas líneas anteriores se omitieron. **Otra sesión** vuelve a la lista y **Cerrar** termina.
