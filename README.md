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

Es un solo archivo: abre `index.html` en el navegador de la tablet (Chrome) o publícalo con GitHub Pages:

1. Sube el repositorio a GitHub.
2. En el repo: **Settings → Pages → Branch: `main` / root → Save**.
3. Abre `https://TU-USUARIO.github.io/tienda-engine/` en la tablet y usa "Agregar a pantalla principal".

## Versiones

Se usa versionado semántico (`MAJOR.MINOR.PATCH`). Al hacer una mejora:

1. Cambia `VERSION` en `index.html`.
2. Anota el cambio en `CHANGELOG.md`.
3. `git commit -am "Descripción"` y `git tag vX.Y.Z`, luego `git push --follow-tags`.
