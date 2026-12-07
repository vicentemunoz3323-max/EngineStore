# Tienda Engine

Tienda para tablet (pensada para la Lenovo Tab One con funda folio) con estilo de editor de motor de videojuegos: panel de jerarquía, viewport, inspector y barra de estado.

## Funciones

- **Catálogo** con búsqueda, filtro por categoría y orden por precio o nombre.
- **Alta de productos**: nombre, precio, existencias, categoría, descripción y hasta 6 fotos (se reducen a 900 px para ahorrar espacio). Sin fotos se genera una portada automática.
- **Eliminar productos** con confirmación.
- **Carruseles de imágenes**: destacados arriba (avanza solo) y uno por cada producto. Se deslizan con el dedo, flechas o teclado.
- **Carrito**: cantidades, subtotal, IVA 16% (precios con IVA incluido) y botón de cobrar que descuenta existencias.
- **Calculadora** flotante que se puede arrastrar, con botón para traer el total del carrito y sumar IVA.
- **Datos**: copiar el catálogo en JSON como respaldo o importarlo en otra tablet.

Los datos se guardan en el navegador de cada dispositivo (localStorage).

## Cómo usarla

La app vive en la carpeta `docs/` y se publica con GitHub Pages (igual que Neon Desk):

1. En el repo: **Settings → Pages → Branch: `main` / `/docs` → Save**.
2. Abre `https://vicentemunoz3323-max.github.io/EngineStore/` en la tablet.
3. En Chrome: menú ⋮ → **Instalar app** (o "Agregar a pantalla principal"). Abre en pantalla completa y funciona sin internet.

## Versiones

Se usa versionado semántico (`MAJOR.MINOR.PATCH`). Al hacer una mejora:

1. Cambia `VERSION` en `docs/index.html` y en `docs/sw.js`.
2. Anota el cambio en `CHANGELOG.md`.
3. `git commit -am "Descripción"` y `git tag vX.Y.Z`, luego `git push --follow-tags`.
