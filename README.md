# Mi salud

App personal para llevar en el móvil tu salud en un solo sitio:

- **Analíticas**: subes el PDF o una foto, Claude extrae los valores y ves cómo evoluciona cada uno en una gráfica.
- **Próximas analíticas y citas**: apúntalas o haz una foto al volante.
- **Regla**: calendario, predicción con tu historial y días fértiles.
- **Tensión** y **azúcar**: registro con gráficas y rangos de referencia.
- **Medicación**: lo que tomas ahora y las tomas de cada día.
- **Médicos**: consultas por especialidad, con informes y recetas adjuntos.

Es una sola página web (sin servidor ni base de datos) que se instala en el móvil como una app.

## Publicarla con GitHub Pages

1. En GitHub, crea un repositorio nuevo (por ejemplo `mi-salud`). Puede ser público: **tus datos nunca se suben al repositorio**.
2. Descomprime el zip en el PC. En la página del repositorio pulsa **uploading an existing file** y arrastra los **8 archivos sueltos** (no la carpeta):
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` y `README.md`.
   Pulsa **Commit changes**.
3. Ve a *Settings › Pages*. En *Build and deployment* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guarda.
4. En uno o dos minutos tendrás la dirección: `https://TU-USUARIO.github.io/mi-salud/`

Si ya tienes otra app en GitHub Pages (por ejemplo `gastos-casa`), no pasa nada: cada una guarda sus datos por separado.

## Instalarla en el móvil

- **iPhone (Safari)**: abre la dirección › botón *Compartir* › **Añadir a pantalla de inicio**.
- **Android (Chrome)**: abre la dirección › menú ⋮ › **Instalar aplicación** (o *Añadir a pantalla de inicio*).

Úsala siempre desde el icono de la pantalla de inicio. En iPhone, Safari puede borrar los datos de las webs que no se visitan en unos días, pero no los de las apps añadidas a la pantalla de inicio.

## Dónde se guardan tus datos

- Todo se guarda **solo en el móvil**, dentro de la propia app. No hay cuentas ni servidores.
- Las fotos y los PDF que adjuntas en Médicos también se quedan en el móvil.
- **Copias de seguridad**: en *Inicio › Copia de seguridad* pulsa **Descargar copia**. Se crea un archivo `mi-salud-copia-FECHA.json` con todos tus datos y archivos. Guárdalo en tu nube (iCloud, Google Drive) o envíatelo por correo.
- **Cambiar de móvil**: instala la app en el nuevo, ve a *Inicio › Copia de seguridad › Cargar una copia*, elige el archivo y pulsa *Restaurar esta copia*.

Haz una copia de vez en cuando: si borras la app o los datos del navegador, se pierde lo que no tengas copiado.

## Leer analíticas y citas

La app lee tus PDF y fotos en el propio móvil, gratis y sin enviar nada a nadie:

- **PDF del laboratorio** (los que descargas de la web del centro u hospital): saca el texto y reconoce las líneas del tipo «Glucosa 98 mg/dL 70 - 110».
- **Fotos o PDF escaneados**: reconoce el texto de la imagen (OCR). Funciona mejor con la foto recta, bien iluminada y sin sombras.
- Siempre te enseña lo que ha encontrado para que lo revises, corrijas o añadas filas antes de guardar.
- La primera vez que lees un PDF o una foto necesita internet para descargar el lector. Después funciona también sin conexión.

### Opcional: lectura más precisa con Claude

Si algún informe no se lee bien, puedes usar Claude. En *Inicio › Opcional: lectura más precisa con Claude* pega una clave de la API (se crea en [console.anthropic.com](https://console.anthropic.com/settings/keys), empieza por `sk-ant-`). Con clave, los archivos se envían a Anthropic y cada lectura tiene un pequeño coste. La clave se guarda solo en ese móvil y no va en las copias. Para volver a la lectura gratuita, pulsa *Quitar clave*.

## Actualizar la app

Sustituye `index.html` (o el archivo que cambie) en el repositorio. La app instalada coge la versión nueva la siguiente vez que se abra con conexión. Tus datos no se tocan.

## Aviso

Esta app sirve para registrar y ver tu evolución; no sustituye la valoración de tu médico. Los rangos de tensión y glucosa son orientativos para adultos, y la predicción de la regla y los días fértiles no sirve como método anticonceptivo.
