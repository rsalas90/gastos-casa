# Gastos de casa

App web para el móvil que importa cada mes los Excel del BBVA (informe general, Bizum, Traspasos y Transferencias), los clasifica y muestra en qué se va el dinero: resumen, movimientos, presupuestos, recurrentes y suministros.

- Los datos se guardan **solo en el dispositivo** donde usas la app.
- Este repositorio no contiene datos personales. Tus movimientos y tus reglas van en un archivo `.json` aparte, que **no se sube aquí**.

## Instalarla en el móvil

- **iPhone (Safari):** abre la dirección de la app, pulsa Compartir y elige **Añadir a pantalla de inicio**.
- **Android (Chrome):** abre la dirección, entra en el menú ⋮ y pulsa **Instalar aplicación** o **Añadir a pantalla de inicio**.

Usa siempre la app desde el icono.

## Cada mes

1. Descarga los cuatro Excel del BBVA y guárdalos en Drive.
2. En la app, ve a **Importar → Elige los archivos** y selecciónalos.
3. Revisa los que salgan sin categoría y pulsa **Guardar**. Si algo no te convence, en **Últimas importaciones** puedes deshacerla.
4. Pulsa **Guardar copia** y deja la copia en Drive.

## Actualizar la app

Sustituye `index.html` en el repositorio y cambia `VERSION` en `sw.js` (por ejemplo, de `gastos-v8` a `gastos-v9`). Tus datos no se tocan.
