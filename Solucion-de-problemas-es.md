# Solución de problemas

| Problema | Qué ayuda |
| --- | --- |
| *Aún no hay ningún runtime instalado* | Ajustes → Runtimes → instala Diffusers. |
| Falla la instalación de un runtime | Mira en Registros. Comprueba la red y luego usa **Actualizar** para volver a instalarlo. Las instalaciones se ejecutan una tras otra; espera a que termine la que está en curso. |
| Algo más va mal | Registros → **Informar de un problema**: elige la sesión, lee el registro (datos personales sustituidos por `****`) y abre con él un issue en GitHub. |
| *Aún no hay ningún modelo instalado para esta página* | Cada página necesita un modelo adecuado: Imagen a imagen necesita uno con img2img, Vídeo un modelo Wan, Ilusión SDXL o SD 1.5. |
| Una descarga necesita un token / licencia | Ajustes → Tokens de acceso; acepta la licencia en la página de Hugging Face del modelo. |
| Muy lento, o el Mac usa memoria de intercambio | Usa un modelo más pequeño o comprimido (4 bits), cierra otras apps, ajusta *Memoria reservada para otras apps* o activa el streaming desde el SSD. |
| Un resultado no se muestra | La comprobación de contenido lo bloqueó; la tarea indica por qué. Sin *Permitir desnudos*, se bloquea cualquier desnudo. |
| La primera tarea de un tipo tarda mucho | El modelo se carga en la memoria, y los modelos auxiliares (ControlNet, filtro, pose) se descargan la primera vez. |
| Faltan Vídeo o Ampliar | Necesitan el runtime ComfyUI. |
| Falta la descripción de la LoRA | La LoRA no tiene página de origen conocida, o Civitai necesita un token para ella. |
| *The LoRA … does not fit this … model* | Se hizo para otro modelo o sub-base (p. ej., FLUX.2 [klein] 9B en lugar de 4B). Elige un modelo de su familia; la página Modelos muestra para cuál es. |
| *Could not tell which model this LoRA was trained for* | Su archivo no nombra ningún tipo de modelo conocido. Impórtala desde su página de Civitai o de Hugging Face, donde el origen indica el modelo base. |
| *… needs diffusers 0.41 or newer* (Qwen-Image 2.1) | Ajustes → Runtimes → **Actualizar** en el runtime Diffusers. |
| *… does not fit into this Mac's memory; streaming it from the SSD needs … GB free disk space* | Libera espacio en ese disco o elige otra carpeta de *Caché del streaming desde el SSD* en Ajustes. |
| *Only … GB of memory free for the planned … GB …: macOS moves other programs to the swap, the picture is usually as fast* | Otras apps u otro motor ocupan unos GB. No hay que hacer nada: la imagen sigue igual de rápida, las apps inactivas pasan al swap (medido hasta 10 GB de falta en un Mac de 24 GB; en 16 GB el aviso fuerte llega desde 4 GB). |
| *Only … GB of memory free for the planned … GB …: this picture may take many times longer* | Otras apps u otro motor ocupan la memoria. Ciérralos o espera a que termine su trabajo y vuelve a iniciar la imagen. |
| Se rechaza el paso de IA de Restaurar | Lo detuvo un límite de seguridad (la tarea indica cuál): pinta los daños con más precisión, sube un poco *Cambio permitido* o desactiva la comprobación de caras en una foto sin caras. |
| macOS no abre la app la primera vez | Ajustes del Sistema → Privacidad y seguridad → **Abrir igualmente** (solo para compilaciones que no se notarizaron). |
