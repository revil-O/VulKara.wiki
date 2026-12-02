# Primeros pasos

### Instalación

VulKara se distribuye como DMG. Ábrelo y arrastra VulKara a *Aplicaciones*. La app y el DMG están firmados con un
Developer ID y notarizados por Apple, así que macOS solo pregunta una vez si quieres abrir una app descargada de
internet. Una compilación firmada pero no notarizada la detiene Gatekeeper en el primer arranque en otro Mac: abre
**Ajustes del Sistema → Privacidad y seguridad**, desplázate hasta el mensaje sobre VulKara y haz clic en **Abrir
igualmente** (o haz Control-clic en la app en el Finder y elige **Abrir**). Solo hace falta una vez.

Con [Homebrew](https://brew.sh) también puedes instalar VulKara desde el terminal: `brew install --cask revil-O/tap/vulkara`. Las versiones nuevas
llegan luego con `brew upgrade --cask vulkara`.

### La pantalla de bienvenida

Al arrancar aparece una ventana con la imagen de la forja: el martillo rúnico golpea el yunque, las chispas se
convierten en píxeles incandescentes y de ellos se forja la valquiria. El nombre une a los dos: Vulcano, el dios romano
de la forja, y Kára, una valquiria de la leyenda nórdica. Debajo del nombre están el lema, la versión y el copyright;
la imagen lleva el icono de la UE *AI GENERATED* en su esquina inferior derecha. Mientras tanto, la app se carga
detrás de la imagen (*Preparando …*); cuando está lista y la pantalla de bienvenida lleva cinco segundos a la vista,
se cierra sola y se abre la app. Un clic (o ↩ o Espacio) la cierra antes, en cuanto la app está lista. La pantalla de
bienvenida es una ventana pequeña propia: aunque en los ajustes de macOS esté activado *Preferir pestañas: Siempre*,
no se abre como pestaña de la ventana principal.

### La página Inicio

![Página Inicio](images/screenshots/es/start.jpg)

La página Inicio muestra tres pasos. Cada paso recibe una marca de verificación cuando está hecho:

1. **Instala un runtime** (Ajustes → Runtimes). Un runtime es el software que ejecuta los modelos. Empieza con
   **Diffusers (Apple GPU)**: ejecuta la mayoría de los modelos y también el importador, la detección de poses y el
   filtro de contenido. **MLX** es más rápido para los modelos FLUX y Z-Image y es el único runtime para Krea 2,
   Ideogram 4 y FLUX 3 Image Klein. **ComfyUI** es opcional y hace falta para vídeo, ampliación y modelos Anima, Lumina 2, Pony V7, MOSS-Image, Ming-Image y Fibo 2.0.
2. **Consigue un modelo** (Modelos → Recomendados). Para una primera prueba, usa *SDXL 1.0* o *DreamShaper XL v2
   Turbo* en un Mac con 16 GB de memoria, o *Stable Diffusion 1.5* en uno con 8 GB.
3. **Crea tu primera imagen** (Texto). Describe la imagen y pulsa **Generar** o ⌘↩. El paso se marca cuando la
   primera imagen está terminada (o cuando el historial ya contiene una), y sigue marcado aunque se vacíe el
   historial.

Debajo de los pasos, la página cuenta los runtimes, modelos y LoRAs instalados.

El menú de arriba a la derecha elige el idioma de la app (*Sistema*, English, Deutsch, Español, Português (Brasil),
Português (Portugal)), lo mismo
que **Ajustes → Apariencia → Idioma**.

**Requisitos del sistema:** macOS 14 (Sonoma) o posterior en Apple silicon (M1 o posterior), al menos 8 GB de memoria (16 GB o más para SDXL,
32 GB o más para los modelos FLUX grandes) y espacio libre en el SSD para los runtimes (unos 1–1,5 GB cada uno) y para
los modelos (2–35 GB cada uno).

**Los Mac con Intel** tienen una versión propia (`VulKara-<versión>-x64.dmg`, también macOS 14 o posterior). Calcula
SD 1.x, SD 2.x y SDXL en el procesador, sin GPU (SD 1.5 a 512 px: unos 15–17 s por paso en un MacBook Pro de 2017 con
8 GB); MLX, ComfyUI, el entrenamiento y modelos más nuevos como FLUX, Chroma o Z-Image no están disponibles allí. Su
PyTorch 2.2.2 es el último para Mac con Intel y tiene vulnerabilidades conocidas que ya no se pueden corregir: por eso
la versión Intel no lee archivos pickle de PyTorch (`.ckpt`, `.pt`, `.pth`, `.bin`), solo `.safetensors` y `.gguf`, no
ejecuta código que venga con un modelo y rechaza una carpeta de modelo que contenga archivos de Python. Usa modelos de
fuentes en las que confíes.
