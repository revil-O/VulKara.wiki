# Historial

![Historial](images/screenshots/es/history.jpg)

Todas las tareas terminadas, de la más reciente a la más antigua, con todos sus ajustes. Una imagen que ya no está
donde se guardó (otro disco, una carpeta movida) se vuelve a encontrar por su nombre en la carpeta `pictures` del
historial o en la carpeta de imágenes; el historial guarda entonces la nueva ruta (resultados y favoritos; el archivo anterior se
conserva como `entries.jsonl.before-repair-<fecha>`).

- **Buscar** encuentra palabras en los prompts, los nombres de modelo y las etiquetas.
- **Seleccionar**: un clic selecciona una entrada, ⌘-clic añade o quita una, ⇧-clic selecciona un intervalo, ⌘A
  selecciona todo y Esc anula la selección.
- **Abrir**: doble clic, ↩ o Espacio abre la vista grande.
- **⌫** traslada las entradas seleccionadas **a la Papelera**, con sus archivos, tras una confirmación.

El panel de una entrada muestra la imagen en grande (hasta la mitad del ancho de la ventana; una imagen vertical solo tan alta como una cuadrada) y, debajo, en el tercio izquierdo,
todos sus botones, uno bajo otro: **Favorito**, **Guardar como**, **Mostrar en el Finder**, **Compartir** y **Copiar imagen** para
cada imagen, y luego los tres botones de la entrada. Al lado, tras una línea, están los ajustes y luego el prompt y el prompt negativo, cada uno con su título.
Siguen ahí mientras la vista grande está abierta. **Tiempo de generación** indica cuánto duró la tarea (con la carga) y
sus segundos por paso (entradas desde 0.7.10): una imagen mucho más lenta que las anteriores salta a la vista.

- **Usar estos ajustes** devuelve el prompt, el modelo, el estilo, el tamaño, la seed, las LoRAs y todos los demás
  ajustes a la página de la que vino la tarea. El modelo se vuelve a encontrar aunque su carpeta se haya movido.
- **Quitar entrada** saca la entrada del historial; los archivos se quedan.
- **Trasladar a la Papelera** quita la entrada y traslada sus archivos a la Papelera de macOS.

**Compartir** abre el menú de compartir de macOS: Mail, Mensajes, AirDrop y cada app que se ofrece ahí, como WhatsApp
o Telegram. **Copiar imagen** pone la imagen en el portapapeles para pegarla en cualquier app, también en Signal o
Threema.

El historial se guarda en su propia carpeta, que puede cambiarse en Ajustes.

### Favoritos

![Favoritos](images/screenshots/es/favorites.jpg)

Cada imagen tiene un pequeño **corazón** en su esquina superior izquierda, en los resultados de las páginas y en el
historial. Aparece cuando el puntero está sobre la imagen; un clic marca la imagen como favorita y el corazón se queda,
relleno. Otro clic quita la marca. Cuando una tarea generó varias imágenes, cada una se marca por separado; en el panel
del historial cada imagen tiene su propio botón **Favorito**.

La página **Favoritos**, una entrada propia de la *Biblioteca* de la barra de navegación, muestra solo las imágenes marcadas, de la más reciente a la más antigua, y funciona como el historial:
la búsqueda, la selección, la vista grande y el panel son iguales. Una imagen cuyo corazón se desmarca sale de la página.
Las marcas se guardan con el historial, así que una entrada quitada se lleva consigo sus favoritos.
