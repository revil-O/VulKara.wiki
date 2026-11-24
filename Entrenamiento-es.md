# Entrenamiento

![Entrenamiento](images/screenshots/es/training.jpg)

Enseña a un modelo una persona, un objeto o un estilo a partir de tus propias imágenes, y produce una LoRA nueva.

1. Ponle **Nombre** a la LoRA. A partir del nombre se crea una **Palabra clave** (por ejemplo `paper_cranes_zqx`);
   puedes cambiarla.
2. **Modelo para entrenar**: SDXL (runtime Diffusers), FLUX.2 [klein], Krea 2, Z-Image o ERNIE-Image (runtime MLX).
3. **Imágenes**: bastan 10–30 imágenes buenas. Usa **Añadir imágenes** o **Añadir una carpeta**. Con una carpeta, los
   archivos `.txt` con el mismo nombre que una imagen se usan como su descripción. Cada descripción empieza con la
   palabra clave. Describe en las descripciones lo que *no* debe aprenderse, como el fondo o la ropa.
4. **Preajuste**: *Prueba rápida* (100 pasos), *Estándar* (500), *A fondo* (1200). También puedes fijar los pasos
   (10–5000), la resolución (512/768/1024), el rango (8/16/32) y la tasa de aprendizaje.
5. **Iniciar el entrenamiento**. Primero cada imagen pasa el filtro de contenido, igual que los resultados (*Comprobando
   las imágenes*; con Permitir desnudos desactivado, ningún desnudo); tus imágenes solo se miran, nunca se modifican ni se
   eliminan. Si alguna no pasa, el entrenamiento no empieza y el panel indica qué imágenes hay que quitar. Las
   descripciones y la palabra clave se comprueban como un prompt. Después, el panel muestra la fase, el paso, la curva
   de pérdida y el tiempo restante. El Mac se mantiene despierto y la generación se pausa durante el entrenamiento.

Al terminar, **Comparar intensidades** abre la LoRA nueva en la comparación. Tiempos aproximados en un M2: SDXL unos
2,5 s por paso a 768 px, FLUX.2 [klein] 4B unos 15 s, 9B unos 30 s, Krea 2 unos 45 s; en el Mac mini M4 con 16 GB, Z-Image Turbo unos 17 s y ERNIE-Image Turbo unos 21 s a 512 px.

**Z-Image**: también se pueden entrenar Z-Image Turbo y Z-Image (Base). Para Turbo se descarga una vez un adaptador
auxiliar (`zimage_turbo_training_adapter` de ostris, Apache-2.0, 0,3 GB) en la carpeta de archivos auxiliares y se
comprueba; conserva los pocos pasos de Turbo durante el entrenamiento. Está pensado para entrenamientos cortos (una
persona, un objeto, un estilo); un entrenamiento muy largo aún puede hacer que Turbo los pierda, por eso por encima de
*Estándar* la nota pasa a ser un **!**. En un Mac con 16 GB el modelo base se entrena en 4 bits (unos 10 GB, sin swap),
desde 24 GB en 8 bits.
**ERNIE-Image** (Turbo y Base) se entrena sin adaptador auxiliar, igualmente en 4 bits con 16 GB (unos 11 GB) y en
8 bits desde 24 GB.

![Entrenamiento con Z-Image Turbo](images/screenshots/es/training_zimage.jpg)
