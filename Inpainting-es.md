# Inpainting

![Inpainting](images/screenshots/es/inpaint.jpg)

Vuelve a pintar una parte de una imagen y conserva el resto.

1. Elige la imagen.
2. **Pintar**: pinta sobre la parte que debe cambiar. **Borrar** quita pintura. **Tamaño** ajusta el pincel (1–30 % del lado
   más corto de la imagen). El botón de flecha deshace el último trazo y la papelera quita toda la pintura.
3. Describe lo que debe aparecer en la parte pintada, o deja el prompt vacío para simplemente quitar algo.
4. **Cambio** (por defecto 100 %): los valores más bajos conservan más de lo que hay.

Los modelos que pueden hacer inpainting son SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2
[klein] y Fibo 2.0. *SDXL Inpainting* (en los modelos recomendados) está entrenado para ello e integra lo nuevo con
limpieza, unos 1½ minutos por imagen en un Mac mini con 16 GB; FLUX.2 [klein] 4B tarda unos 2 minutos y pinta más
detalle; *FLUX.1 Fill [dev]* (también recomendado, necesita un token de Hugging Face) integra mejor, unos 13–14 minutos. Con FLUX.1 [dev] o [schnell] la página avisa de que puede quedar un contorno tenue de la parte pintada. Con el prompt vacío se quita la parte pintada: LaMa la rellena primero a partir de su entorno y el modelo solo
la retoca (**Cambio** como mucho 40 %), así no se inventa nada nuevo. Fibo 2.0 repinta la parte
pintada como dice el prompt (*una pequeña cabaña roja*) y no usa **Cambio**; fuera de la máscara la imagen se queda
píxel a píxel.
