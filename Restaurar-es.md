# Restaurar

![Restaurar](images/screenshots/es/restore.jpg)

![Una foto hecha con IA envejecida y restaurada por VulKara: polvo y arañazos eliminados, detalles reparados, la cara restaurada](images/restore_example.jpg)

**Varias imágenes a la vez** también funciona aquí, como en Mejorar: cada imagen se restaura entera con los pasos y la
nota elegidos (una máscara pintada y la vista previa pertenecen a una imagen y se omiten; las caras se buscan en cada
imagen). El modelo de IA se carga una vez para todo el lote: en un Mac mini de 16 GB seis imágenes con *Daños graves*
tardaron 153 s la primera y unos 120 s cada una de las demás.

![Un lote de imágenes en Restaurar](images/screenshots/es/restore_batch.jpg)

Restaura fotos antiguas: dominantes de color, colores desvaídos, imágenes y caras suaves o borrosas, arañazos, pliegues,
manchas, agujeros, y blanco y negro. Elige la foto (o suéltala sobre el campo) y pulsa **Restaurar** o ⌘↩. Una foto en
blanco y negro o virada se reconoce y se le activa *Colorear una foto en blanco y negro*.

Una foto con perfil de color (Display P3, Adobe RGB o HDR como *Rec. 2020 PQ*, que escriben algunas apps de ampliación
y los iPhone) se convierte primero a sRGB; leída sin su perfil saldría plana y gris. Esto vale para todas las páginas que
admiten una imagen.

**Pasos** (cualquier combinación):

| Paso | Cómo |
| --- | --- |
| **Corregir dominante de color y contraste** | Sin modelo: balance de blancos (una dominante roja o amarilla se neutraliza; una foto en blanco y negro virada pasa a gris neutro), niveles y contraste local solo sobre la luminosidad. Los tonos claros se comprimen en lugar de recortarse, así que un vestido blanco conserva sus pliegues. **Intensidad** 20–100 % (por defecto 80 %). |
| **Reparar daños (IA)** | Un modelo FLUX.2 edita la foto (Modelos → Recomendados: FLUX.2 [klein]). **Pasos del modelo** 2–12. Sin pintura, repinta toda la foto: la ropa suave, las hojas y los fondos reciben detalle real, pero las caras pueden convertirse en las de otras personas; por eso, cuando *Restaurar caras (IA)* está activado, las caras se toman de la foto antes de la reparación. **LoRA de consistencia (FLUX.2 [klein] 4B)**, activada por defecto: la LoRA de lrzjason (Apache-2.0, 0,4 GB, se descarga una vez) mantiene la reparación más cerca de la foto y los arañazos desaparecen mejor; necesita unos 1,7 GB más de memoria. Otros modelos reparan sin ella. Con FLUX.2 [klein] 9B y una foto en blanco y negro o en sepia aparece un aviso: 9B la tiñe al repararla, 4B con el LoRA de consistencia mantiene su color. |
| **Quitar polvo y arañazos** | Sin ningún modelo tuyo: las motas pequeñas y los arañazos finos que destacan sobre un entorno uniforme se detectan y se rellenan con lo que los rodea (LaMa). Las hojas y la tela no se tocan, ni tampoco los ojos y la boca. **Sensibilidad** 0–100 % (por defecto 50 %); una mayor detecta motas más tenues y, de vez en cuando, también algún detalle pequeño de la foto (la vista previa lo muestra). |
| **Reconstruir detalles suaves (IA)** | Real-ESRGAN (el modelo auxiliar de Ampliar, 64 MB) reconstruye los bordes y las texturas de toda la foto: la reduce en la medida en que está borrosa (**Suavidad de la foto** × 1,25–3, por defecto × 2) y la vuelve a ampliar cuatro veces. **Intensidad** 20–100 %. Afina lo que la foto aún muestra; la textura que se ha perdido por completo (tela, hojas) solo la inventa *Reparar daños (IA)*. |
| **Restaurar caras (IA)** | CodeFormer (0,4 GB, se descarga una vez) restaura caras borrosas, tomadas de la foto antes de los pasos con IA. **Fiel a la foto** 50–100 % (por defecto 90 %): los valores más bajos inventan más detalle. **Intensidad** 20–100 % (por defecto 60 %). Las caras de menos de unos 14 píxeles no se tocan. La licencia de CodeFormer solo permite el uso no comercial. **Modelo de caras**: CodeFormer (por defecto, más nítido, más contraste, alisa la piel mayor) o RestoreFormer++ (0,3 GB, se descarga una vez, Apache-2.0: más suave, conserva más las arrugas de las caras mayores; «Fiel a la foto» no se aplica a él). Ambos tardan un tercio de segundo por cara. |
| **Colorear una foto en blanco y negro** | DDColor (0,9 GB, se descarga una vez) añade color a la luminosidad de la foto, así que ninguna forma ni detalle puede cambiar. **Intensidad del color** 50–150 %. |
| **Menos grano, detalles más nítidos** | Sin modelo: se reduce el ruido de la luminosidad y se enfocan sus bordes; el color solo se suaviza un poco. **Intensidad** 10–100 %. |

**Las caras** que CodeFormer va a restaurar se muestran sobre la foto como marcos redondeados y numerados. Arrastra un
marco sobre la cara cuando la detección no acierte, u omite una cara con su **×**; **Buscar de nuevo** vuelve a poner los
marcos. Las caras las encuentra YuNet (un pequeño detector de caras que se descarga una vez).

**Tamaño del resultado**: *Como la foto* o *El doble de tamaño*.

**Vista previa** restaura solo una parte de la foto, rápidamente: lo que hayas ampliado (⌘ + desplazamiento) o, si no,
la cara más grande (o el centro), como máximo 768 píxeles. No se guarda en el historial. Encima del campo de nota, el
**control de comparación** muestra la vista previa o el resultado más reciente de la foto sobre el original: a la
izquierda de la línea, el cambio; a la derecha, el original. Arrastra la línea (o muévela con ← → cuando tenga el foco);
⌘ + desplazamiento amplía ambos.

**En un Mac con 16 GB** la reparación con IA también funciona: pinta a aproximadamente un megapíxel con las proporciones
de la foto y su resultado se devuelve al tamaño de la foto, así que un escaneo grande no necesita más memoria que una
imagen normal de FLUX.2 [klein] (una foto de 768 × 1024 con 12 GB reservados: 5 minutos en un M2).

**Pinta los daños**: con el pincel (como en Inpainting) pinta sobre arañazos, pliegues, manchas y agujeros. Ahí repara la
IA; en el resto, la foto se queda como está. Antes de que la IA vea la foto, los lugares pintados se rellenan con su
entorno mediante LaMa (un pequeño modelo de relleno, Apache 2.0, se descarga una vez; sin él se usa un relleno más
sencillo), así que el modelo solo tiene que refinarlos. Sin pintura, la IA puede tocar toda la foto, dentro del cambio
permitido.

**Límites de seguridad** para el paso con IA:

- **Conservar el original fuera de los daños pintados**: el resultado se compone del original y de los lugares
  reparados.
- **Rechazar resultados con caras cambiadas**: las caras del resultado se comparan con las de la foto.
- **Cambio permitido** (1–30 %, por defecto 6 %): cuánto puede cambiar la estructura de la foto.
- **Reglas para la IA**: reglas fijas que se envían siempre (solo quitar daños; conservar la composición, cada persona,
  cara, expresión, pose y peinado, la ropa, los objetos y los textos; no añadir, quitar ni inventar nada), y tus
  **reglas propias**, p. ej. *Conservar el número de la casa*. Las reglas propias se conservan para todas las restauraciones.

Una reparación que incumple un límite de seguridad se rechaza indicando el motivo.

Las **plantillas** fijan los pasos, los límites de seguridad y la nota para los tipos habituales de fotos antiguas:
*Blanco y negro, dañada*, *De blanco y negro a color*, *Dominante de color (roja o amarilla)*, *Foto en color desvaída*,
*Solo colorear* y *Daños graves (pliegues, agujeros)*. Debajo del campo de nota, **Guardar como plantilla** guarda los
pasos, los límites de seguridad y la nota actuales con un nombre propio; las plantillas propias aparecen después de las
incluidas y se eliminan con su **×**.

La **nota** es un campo de texto de tres líneas (se puede agrandar desde su esquina inferior derecha) para lo que muestra
la foto, p. ej. *una foto de boda de los años 50*; ayuda a la IA.

### Escaneos: fotos de un escáner plano

![Escaneos](images/screenshots/es/scans.jpg)

**Escaneos** (en el menú, debajo de Restaurar) recorta las fotos de escaneos de escáner plano: el blanco de la tapa del
escáner alrededor desaparece, cada foto se endereza y varias fotos en un escaneo pasan a ser un archivo cada una.
Arrastra escaneos PNG o JPEG a la página, o elige archivos o una carpeta entera con **Cargar escaneos …**; las fotos se
encuentran al instante, sin IA (alrededor de un segundo para un escaneo A4 a 600 dpi).

Cada foto recibe un marco numerado. Arrastra el marco para moverlo, sus esquinas y bordes para cambiar el tamaño, y el
tirador redondo de arriba para enderezarlo a mano. **↻** gira 90° en el sentido de las agujas del reloj una foto que
estaba de lado o del revés; la flecha del centro indica qué lado queda arriba. **×** quita un marco y con **Nuevo
marco** dibujas uno sobre una foto que no se encontró (puede pasar con una foto clara sobre una tapa blanca). El borde
blanco de papel de las copias antiguas se recorta junto con la tapa. Una foto partida en dos marcos (una franja clara la cruza): quita ambos y dibuja uno; dos fotos
a menos de un milímetro: dibuja un marco para cada una.

**Imágenes y documentos fotografiados.** Un cuadro en la pared, un cartel, una página sobre la mesa: **Fotografiado …**
(junto a **Cargar escaneos …**), o una foto JPEG, PNG o HEIC/HEIF de un móvil arrastrada a la página, no se lee como
escaneo de escáner plano sino como imagen fotografiada. VulKara busca la página como un cuadrilátero y la recorta como
un rectángulo recto en un solo paso. El marco tiene **cuatro esquinas que arrastras una a una**, y en la app cambias un
marco entre *rectángulo* y *cuadrilátero*. La **Proporción** fija la forma del resultado: *Como se encontró* (estimada
a partir del propio cuadrilátero), *A4*, *A5*, *Letter*, *10 × 15* o *Cuadrado*. Consejo: si la foto estaba inclinada
justo de delante hacia atrás, la estimación es incierta; elige entonces un tamaño de papel. La página tiene que
destacar del fondo y ocupar al menos una quinta parte de la foto; si no se encuentra, ajusta el marco a mano.

![Escaneos: una imagen fotografiada](images/screenshots/es/scans_photographed.jpg)

**Exportar todo** guarda cada foto como PNG con el nombre de su escaneo, p. ej. *Álbum 3 – Foto 1.png*, en la carpeta de
exportación (Ajustes → Carpetas → *Carpeta de exportación*, por defecto `~/VulKara/scans`; Revelar usa la misma carpeta). Los números siguen el lugar de
las fotos en el escaneo, fila por fila desde arriba. Un escaneo de 16 bits da fotos de 16 bits; se conservan los DPI y
el perfil de color. Nunca se sobrescribe un archivo: el nuevo recibe (2), (3) …

**Restaurarlas en Restore** envía todas las fotos exportadas a Restaurar como lote, con **También a la carpeta de
exportación** activado: cada foto restaurada se copia allí como *… – restaurada.png*, junto a la foto recortada, que
queda igual. Las fotos restauradas tienen 8 bits por color.

### Revelar: fotos RAW y HEIC

![Revelar](images/screenshots/es/develop.jpg)

**Revelar** (en el menú, debajo de Escaneos) revela fotos RAW (DNG, NEF/NRW, CR2/CR3, ARW/SRF/SR2, RAF, RW2, ORF, PEF,
SRW, 3FR, IIQ, ERF, MOS, X3F) y las fotos HEIC/HEIF de los móviles, sin tocar los originales: los ajustes de cada foto
se guardan en la carpeta de datos de VulKara, junto a tus fotos no se escribe nada. Usa Core Image de Apple en el Mac,
así que no hay modelo ni nada que descargar. Qué cámaras funcionan depende de la versión de macOS (macOS 27.2 conoce 917
modelos de cámara); una cámara que macOS no conoce se indica con claridad. La página solo está en la app, no en la
interfaz web remota.

Arrastra fotos a la página, o elige archivos o una carpeta entera con **Cargar fotos …** (después **Añadir fotos**).
Elige una foto de la lista y cámbiala con los controles; la vista previa responde en una fracción de segundo.

**Carpetas y teclas.** Una carpeta arrastrada o elegida aporta sus fotos, ordenadas por nombre con números (IMG_2 antes
de IMG_10), no las de sus subcarpetas; una sin fotos lo indica. VulKara solo recibe acceso a los archivos de las fotos, nunca a la carpeta. Con la lista enfocada, **↑** y **↓**
eligen la foto anterior o siguiente (**Inicio** y **Fin** la primera y la última), **Supr** quita la elegida de la lista
(nunca del disco; **Deshacer** en el aviso la devuelve a su sitio, con su marca y sus ajustes) y la **barra espaciadora** la marca o desmarca; mientras escribes en un campo, como el nombre de un
preajuste, las flechas se quedan en el campo. Un marco de recorte en el que has hecho clic se mueve con las flechas un
1 % de la foto (con **⌥** un 0,2 %); con **⇧** las flechas cambian su tamaño, también con una proporción fija.

**La lista de fotos.** Cada fila tiene tres controles juntos, todos con el nombre del archivo: la foto misma (la abre), una casilla para marcarla y un botón para quitarla de la lista; la lista no es un listbox, así que VoiceOver y otros lectores de pantalla llegan a cada control con **Tab** y leen su nombre. Las teclas de arriba funcionan como antes.

- **Auto** deja que macOS sugiera valores; se convierten en valores normales de los controles que puedes cambiar.
  **Restablecer** vuelve a los valores de la cámara, incluidos el recorte y el giro.
- **Luz**: *Exposición*, *Contraste*, *Luces*, *Sombras* y *Recuperar luces* (necesita macOS 26 o posterior y una cámara
  que lo ofrezca).
- **Color**: *Temperatura*, *Matiz*, *Intensidad*, *Saturación*.
- **Ruido y nitidez**: *Ruido (luminancia)*, *Ruido (color)*, *Nitidez*, *Detalle* y *Moiré*, donde la cámara los
  ofrece. **Objetivo**: *Corrección del objetivo*, solo donde la foto lo admite.
- **Recortar y girar**: una proporción (o *Libre*), un giro de un cuarto en el sentido de las agujas del reloj y
  *Enderezar*; la parte más oscura se recorta.
- **Antes / después** compara la foto con la versión de la cámara.
- **Ajustes preestablecidos** guardan los controles con un nombre (guardar, aplicar, eliminar), nunca el recorte ni el
  giro.
- **Otras fotos**: **Aplicar a todas** copia los ajustes de esta foto a las demás (o a las marcadas); el recorte y el
  giro solo se copian con la casilla **con recorte y giro**.

**Exportar** guarda las fotos como JPEG (sRGB, calidad 92) o TIFF 16 bits (Display P3) en la carpeta de exportación
(Ajustes → Carpetas → *Carpeta de exportación*, la misma que usa Escaneos). Nunca se sobrescribe un archivo: el nuevo
recibe (2), (3) … Toda la información de la cámara, incluida la ubicación GPS, se conserva en las fotos exportadas.
Mientras se generan imágenes, la exportación espera (*Esperando a que
terminen las imágenes …*) y después arranca; **Detener** la termina. Una foto cuyo archivo se movió o se renombró, o cuyo disco no está
conectado, se indica enseguida como *no encontrada*.

Si algunas fotos no se pueden exportar (archivo dañado, carpeta llena o protegida), las demás se guardan igualmente; la
página indica *n guardadas, m con error* con una lista de los archivos y los motivos, y la mantiene hasta la siguiente
exportación. **Seguir con Restore** y **Seguir con Enhance** preguntan entonces si seguir solo con las guardadas. Tras **Detener**, la página indica *n guardadas, m sin exportar* y
enumera las fotos sin exportar; detener no cuenta como error, y los dos botones también preguntan antes.

**Seguir con Restore** y **Seguir con Enhance** exportan primero y abren exactamente esos archivos allí como lote.
Restore también escribe sus resultados en la carpeta de exportación (como Escaneos); los resultados de Enhance van al
historial como siempre.

En un Mac mini M4 de 16 GB la primera vista previa de una foto de 24 megapíxeles tarda unos 0,3 s, cada cambio
siguiente una fracción de eso, y seis fotos de 24 a 61 megapíxeles se exportan en 2,0 s como JPEG o 3,5 s como TIFF de
16 bits ([Mediciones](https://github.com/revil-O/VulKara/blob/main/docs/MEASUREMENTS.md)).
