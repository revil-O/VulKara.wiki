# Editor de poses

![Editor de poses](images/screenshots/es/pose.jpg)

Crea esqueletos de pose (OpenPose: cuerpo, manos y cara) para el control *Pose* de Texto a imagen.

- **Arrastra** un punto para moverlo. **Arrastrar con ⇧** mueve a toda la persona, o solo la mano o la cara que se ha
  agarrado. Mover una muñeca mueve su mano; mover la nariz mueve la cara.
- **Doble clic** en un punto lo oculta, por ejemplo para una mano detrás de la espalda. Los puntos ocultos se muestran
  discontinuos, y otro doble clic los vuelve a mostrar.
- **Personas**: Persona 1…n. La **plantilla** ofrece poses de cuerpo entero (De pie, Pose en T, Brazos arriba, Caminando,
  Corriendo, Sentado, Modelo, Pasarela, Girando, Inclinado, Pensativo, De rodillas, A cuatro patas, Tumbado, Recostado) y
  retratos (sonriendo, mano en la barbilla, manos en la cara, saludando, signo de la paz …). **Añadir** añade una persona
  con la plantilla, **Aplicar** da la plantilla a la persona seleccionada, **Reflejar** la voltea y **Eliminar** la borra.
- **Manos**: Abierta, Relajada, Puño, Señalando, Paz, Pulgar arriba, OK, Plana, cerrada, Índice en la mejilla,
  Ligeramente doblada.
- **Cara**: Neutral, Sonrisa, Boca abierta, Sorpresa, Tristeza, Ojos cerrados.
- **Giro y tamaño**: ±15° y ×1,1 / ÷1,1, para la persona o la parte seleccionada.
- **Desde una foto**: detecta a las personas de una foto. Necesita el runtime Diffusers. *Mostrar la foto* coloca la
  foto debajo de los esqueletos.
- **Usar en Texto a imagen** envía el esqueleto como imagen de control de pose, junto con su tamaño. **Guardar PNG** lo
  guarda como archivo.

Las poses funcionan con SD 1.5 (solo el cuerpo), SDXL y FLUX.1. Elimina la cara de una persona cuya cara vaya a quedar
cubierta.
