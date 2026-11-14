# Inpainting

![Inpainting](images/screenshots/es/inpaint.jpg)

Vuelve a pintar una parte de una imagen y conserva el resto.

1. Elige la imagen.
2. **Pintar**: pinta sobre la parte que debe cambiar. **Borrar** quita pintura. **Tamaño** ajusta el pincel (1–30 % del lado
   más corto de la imagen). El botón de flecha deshace el último paso y la papelera quita toda la pintura. Una línea
   fina blanca y negra alrededor del naranja muestra el borde de la máscara en imágenes claras y oscuras.
3. Describe lo que debe aparecer en la parte pintada, o deja el prompt vacío para simplemente quitar algo.
4. **Cambio** (por defecto 100 %): los valores más bajos conservan más de lo que hay.

![Seleccionar sujeto](images/screenshots/es/inpaint_select.jpg)

**Seleccionar sujeto** encuentra el sujeto de la imagen (una persona, un animal, un objeto en primer plano) con Apple
Vision en este Mac, sin descarga, y lo añade a la máscara: en menos de un segundo, unos segundos la primera vez tras
un inicio. **Seleccionar con clic** selecciona lo que pulsas con SAM 2.1, la herramienta de selección de la página
Mejorar (instálala allí primero): un clic añade, ⌥-clic quita, y la selección se calcula de nuevo con todos los clics
de la serie. Ambas se suman a lo pintado; **Pintar** y **Borrar** funcionan encima como siempre, y el botón de flecha
deshace una selección o un clic cada vez. Una imagen sin un sujeto claro (un paisaje) muestra un aviso en su lugar;
entonces pinta la máscara o selecciona con clic. Ambas funcionan mientras se ejecuta un trabajo, y ninguna está en la
interfaz web remota.

![Varios sujetos, uno quitado](images/screenshots/es/inpaint_subjects.jpg)

Con **varios sujetos** (botellas, platos, personas separadas) cada uno recibe su propio contorno y **Seleccionar
sujeto** queda activado: un clic en un sujeto lo quita de la selección y otro clic lo vuelve a añadir; uno quitado
conserva un contorno punteado, y el botón de flecha deshace estos clics de uno en uno. **Pintar**, **Borrar** o
**Seleccionar con clic** lo terminan; **Seleccionar sujeto** lo vuelve a activar mientras la selección de sujetos sea
el último paso. Las personas sentadas muy juntas a menudo se detectan como un solo sujeto; entonces selecciona una de
ellas con clic. **Seleccionar con clic** toma primero el objeto entero (toda la persona, no solo la cara pulsada); otro
clic en el mismo sitio toma una parte más pequeña (el torso, luego la cara), y uno más de nuevo el conjunto. En la
página Mejorar funciona igual.

![Eliminar](images/screenshots/es/inpaint_remove.jpg)

**Repintar | Eliminar**: **Eliminar** quita el objeto pintado sin prompt ni modelo de imagen; su lugar se rellena a
partir del entorno.

- **Rápido**: LaMa, alrededor de un segundo en la CPU; ideal para objetos pequeños sobre un fondo tranquilo.
- **A fondo**: RORem, un modelo entrenado para eliminar objetos (Apache-2.0, 6,5 GB, se descarga una vez tras una
  pregunta). Unos 25 s con la carga y 9 GB de memoria en un Mac mini con 16 GB; libera antes el modelo de imagen
  cargado. Pinta un fondo creíble en zonas grandes.
- **Auto** (por defecto): con ObjectClear descargado, siempre **Con sombras**: en 28 imágenes con edificios y calles, LaMa y RORem dejaron la sombra oscura bajo los coches, incluso pequeños (MEASUREMENTS 7cb). Sin ObjectClear: LaMa por debajo del 15 % de la imagen, RORem por encima. Sin RORem, Auto también rellena las
  zonas grandes con LaMa.
- **Con sombras**: ObjectClear, un modelo entrenado para eliminar un objeto junto con su sombra y su reflejo (7,3 GB, se
  descarga una vez tras una pregunta). Pinta el objeto: una sombra en el suelo o un reflejo más oscuro que lo toque se va
  con él; pinta también un reflejo claro. Fuera de la parte pintada solo sustituye lo que aclara, como una sombra. Las personas que Apple Vision encuentra y que no pintaste se quedan como están (hasta cuatro, sobre todo las de delante). Una persona justo al lado del objeto aún puede quedar borrosa: ObjectClear pinta el borde suave de la parte pintada a partir de su propia imagen más pequeña; usa A fondo o Comparar ahí. De vez en cuando, sobre todo con la parte pintada a grandes rasgos, ObjectClear vuelve a pintar el objeto en lugar de eliminarlo; VulKara lo detecta y rellena la parte de nuevo como Auto sin ObjectClear (la nota del trabajo lo indica). Las
  caras de otras personas se quedan como están si el detector de caras de Restaurar está descargado y las encuentra;
  una cara cuyos ojos, nariz o boca pintes cuenta como pintada. Unos 1–1,5 min por imagen con la carga y unos 8 GB de memoria en un Mac mini con 16 GB; libera antes el
  modelo de imagen cargado. Úsalo cuando con los otros métodos queda una mancha oscura o un reflejo; en imágenes sin
  sombra no aporta nada frente a A fondo. Su licencia (S-Lab License 1.0) solo permite el uso no comercial.
- **Comparar**: una imagen con cada método de este Mac (Rápido, y A fondo y Con sombras si están descargados), una
  junto a otra en los resultados, para quedarte con la mejor. Todos los métodos se inventan algo de vez en cuando, más
  en zonas grandes: una mesa que sigue donde terminaba, un objeto que nunca estuvo. También ayuda eliminar un objeto
  cada vez. Tras Comparar no se ofrece Eliminar otra vez: abre la imagen que te quedas y sigue desde ahí.

La parte pintada se amplía un 1,5 % del lado más largo de la imagen, sus colores se ajustan al entorno y se funde con
suavidad; fuera de ella la imagen queda como está. La sombra del objeto solo desaparece si también se pinta, o con **Con
sombras**. **Eliminar otra vez** vuelve a eliminar en el último resultado con la misma máscara, para restos. En la
interfaz web remota, RORem y ObjectClear solo se pueden descargar en el Mac.

Los modelos que pueden hacer inpainting son SD 1.x, SD 2.x, SDXL, SD 3.5, FLUX.1, Chroma, Qwen-Image, Z-Image, FLUX.2
[klein] y Fibo 2.0. *SDXL Inpainting* (en los modelos recomendados) está entrenado para ello e integra lo nuevo con
limpieza, unos 1½ minutos por imagen en un Mac mini con 16 GB; FLUX.2 [klein] 4B tarda unos 2 minutos y pinta más
detalle; *FLUX.1 Fill [dev]* (también recomendado, necesita un token de Hugging Face) integra mejor, unos 13–14 minutos. Con FLUX.1 [dev] o [schnell] la página avisa de que puede quedar un contorno tenue de la parte pintada. Con el prompt vacío se quita la parte pintada: LaMa la rellena primero a partir de su entorno y el modelo solo
la retoca (**Cambio** como mucho 40 %), así no se inventa nada nuevo. Fibo 2.0 repinta la parte
pintada como dice el prompt (*una pequeña cabaña roja*) y no usa **Cambio**; fuera de la máscara la imagen se queda
píxel a píxel.
