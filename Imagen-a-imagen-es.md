# Imagen a imagen

![Imagen a imagen](images/screenshots/es/image.jpg)

Convierte una imagen existente en una nueva: otra estación, otro estilo, un boceto convertido en pintura.

- **Elige una imagen**: haz clic en el campo o suelta en él un archivo de imagen (PNG, JPEG, WebP o BMP). El clic abre
  el selector de imágenes: tus resultados del historial, los más recientes primero, con búsqueda (prompt, modelo,
  página) y un filtro *Favoritos*; un clic toma una imagen. **Desde el disco …** abre en su lugar el diálogo de
  archivos.
- **Hacer zoom en la imagen** (aquí y en Inpainting, Mejorar, Ampliar y Restaurar, también al pintar una máscara o
  seleccionar objetos): ⌘-desplazamiento o pellizcar acerca hacia el puntero, hasta el 800 %; después, el
  desplazamiento mueve la imagen, igual que arrastrar con Espacio o el botón central del ratón. Los pequeños controles
  de la esquina inferior derecha (aparecen cuando el puntero está sobre la imagen) alejan, acercan y la vuelven a
  ajustar. Pintar y hacer clic siguen funcionando con el zoom.
- **Cambio** (0,05–1): cuánto se aleja el resultado de la imagen. Con 0,3 cambian los colores y los detalles; con 0,6
  cambia el motivo y se mantiene la composición; por encima de 0,8 queda poco de la imagen. Los modelos FLUX.2 y
  Qwen-Image 2.1 no usan este control deslizante; toman la imagen como referencia. Fibo 2.0 tampoco: cambia la imagen
  como dice el prompt (*conviértela en una noche nevada*) y el resto se queda igual. En **Más imágenes** toma hasta
  tres imágenes más: en el prompt la imagen de arriba es <image_1> y estas son <image_2> a <image_4> (*viste a la
  persona de <image_1> con el vestido de <image_2>*). Cada imagen más alarga los pasos y necesita más memoria: con
  cuatro imágenes un paso tarda entre 3,5 y 4 veces más que con una (de 20 a 23 minutos por edición a 1024 px en un
  M2), en ComfyUI con unos 5 GB más de memoria, en MLX con unos 2 GB más.
- **Mantener la imagen (FLUX.2 [klein] 4B)**: cambia solo lo que pide el prompt y mantiene el resto: la misma costa
  en una noche nevada, un abrigo rojo sin ningún otro cambio. Sin la opción, klein pinta la imagen de nuevo (otra
  costa, otro fondo). Un cambio fuerte de estilo sale más suave (una acuarela a partir de una foto queda cerca de la
  foto). Usa la LoRA de consistencia de lrzjason a media fuerza (Apache-2.0, 0,4 GB, se descarga la primera vez);
  desactivada al principio. Unos 0,3 GB más de memoria; 9B edita sin ella.
- **Prompt desde imagen**: escribe un prompt para la imagen elegida: motivo, entorno, luz, colores, estilo y cámara en
  un párrafo en inglés, que puedes cambiar antes de crear. Lo hace Qwen3-VL 2B (Qwen, Apache-2.0) en este Mac, en unos
  15 s en un Mac mini M4; se descarga una vez (4,1 GB), el modelo de imagen cargado se libera para ello y el botón
  espera mientras hay un trabajo en marcha. Un prompt que ya está en el campo solo se sustituye tras una pregunta. Los
  colores de una foto en blanco y negro son una suposición (llamó verde oscuro a un seto gris). No está en la interfaz
  web remota.
- El resultado tiene las proporciones de la imagen. Para otro tamaño, marca **Tamaño propio en lugar de las
  proporciones de la imagen**.
- Todos los demás ajustes funcionan como en [Texto a imagen](Texto-a-imagen-es#3-texto-a-imagen).

<table>
<tr>
<td><img src="images/lighthouse.jpg" alt="antes"><br><sub>Texto a imagen</sub></td>
<td><img src="images/lighthouse_snow.jpg" alt="después"><br><sub>Imagen a imagen, cambio 0,6: <i>the same lighthouse in a snow storm</i></sub></td>
</tr>
</table>
