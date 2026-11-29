# La ventana

| Parte | Qué hace |
| --- | --- |
| **Barra de navegación** (izquierda) | Agrupa las páginas, cada grupo con un tono propio: *Inicio*; *Crear* (imágenes nuevas): Texto, Imagen, Lienzo, Vídeo, Ilusión; *Editar* (una imagen que ya tienes): Inpainting, Mejorar, Ampliar, Restaurar, Escaneos, Revelar; *Herramientas*: Pose, LoRA, Entrenar; *Biblioteca*: Modelos, Historial, Favoritos, Consejos. En una ventana demasiado baja para todos, la barra se ensancha y muestra los grupos en dos columnas. Los iconos de abajo abren Ajustes, Registros, Cambios, Licencias y Acerca de. |
| **Área de trabajo** (centro) | La entrada de la página (prompt, imagen, lienzo) y, debajo, los resultados de esta página. Un resultado cuyo archivo se eliminó o se movió aparece como *Falta el archivo*; <img src="images/icons/x.svg" width="14" height="14" alt="×"> lo quita de la lista. |
| **Panel de ajustes** (derecha) | Modelo, estilo, tamaño y todo lo demás que da forma al resultado. |
| **ⓘ** y **!** | Pequeñas insignias naranjas cuyo texto se abre al pasar el puntero por encima: **ⓘ** (un anillo) es información sin más, **!** (relleno) indica que la app hace algo distinto de lo estándar, p. ej. valores que difieren de la sugerencia del modelo o un modelo que se ejecuta con streaming desde el SSD. |
| **Barra de tareas** (abajo) | La tarea en curso: progreso, tiempo restante, segundos por paso y **Cancelar**. Cuatro indicadores muestran lo que está haciendo el Mac: la memoria que ocupan VulKara y sus motores, la CPU y la GPU como medidores de nivel, y las cachés del streaming desde el SSD con el espacio que queda en su disco (naranja por debajo de 20 GB). Un clic en ellos abre **Hardware**. **Cola** abre la lista de todas las tareas. |

Las páginas siguen vivas al cambiar entre ellas. Un prompt a medio escribir sigue ahí cuando vuelves, igual que un
lienzo o una pose. Cada página de generación recuerda además sus ajustes tras reiniciar.

### La cola

- Las tareas se ejecutan **de una en una**, en el orden en que se añadieron. Puedes añadir más tareas mientras una
  está en curso.
- **Imágenes** > 1 añade una tarea por imagen. Las seeds cuentan hacia arriba desde la seed elegida, o desde una
  aleatoria, de modo que cada imagen de una serie se puede volver a crear.
- En el panel de la cola, **Cancelar** detiene la tarea en curso y **Eliminar** saca de la lista una tarea en espera o
  terminada. **Quitar terminadas** vacía la lista de tareas terminadas.
- Cuando termina la última tarea en espera, el Mac reproduce un sonido corto. Puedes desactivarlo en Ajustes →
  Contenido → *Reproducir un sonido cuando la cola esté terminada*.
- Ninguna tarea empieza mientras se entrena una LoRA.
- Cerrar la ventana no detiene las tareas: VulKara sigue en marcha con su icono en la barra de menús (la tarea en
  curso, su progreso y cuántas esperan; **Abrir VulKara**, **Monitor**, **Comprobar actualización…**, **Ajustes**). **Salir de VulKara** (⌘Q, o en el
  menú del icono) lo cierra junto con sus motores; con el acceso remoto activado, la interfaz web remota sigue
  accesible hasta entonces, y el menú del icono lo indica. **Ajustes…** en el menú de la app tiene ⌘, .
