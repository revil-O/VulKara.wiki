# Normas de contenido

Las licencias de los modelos prohíben, entre otras cosas, el contenido sexual con menores y las imágenes íntimas de
personas reales sin su consentimiento. VulKara lo hace cumplir:

1. **Comprobación del prompt**: un prompt que combina términos sexuales con términos referidos a menores (en inglés y
   en alemán, incluidas edades por debajo de 18) se rechaza antes de calcular nada.
2. **Pregunta de consentimiento**: un prompt sexual combinado con una imagen de entrada pregunta si las personas que
   aparecen han dado su consentimiento: **Sí, continuar** envía la tarea, **No, cancelar** la descarta.
3. **Comprobación del resultado**: cada resultado se comprueba antes de mostrarse, y la comprobación bloquea ante
   fallos: un resultado que no puede comprobarse no se muestra. Los desnudos junto con un probable menor se bloquean
   siempre. Mientras *Permitir desnudos* está desactivado, se bloquea cualquier desnudo. Un resultado bloqueado se borra,
   y la tarea indica por qué. En los vídeos se comprueban fotogramas de muestra.
4. **Marcado de IA**: las imágenes llevan metadatos XMP (`trainedAlgorithmicMedia`, herramienta de creación *VulKara*,
   modelo), y los vídeos llevan un comentario.

Los modelos de filtro (unos 330 MB cada uno) se descargan la primera vez que hacen falta.
