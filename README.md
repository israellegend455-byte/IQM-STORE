# IQM Store

Catálogo estático (HTML + fotos). Sin build: Render publica la carpeta `public/`.

- Cambiar productos o precios: arreglo `P` dentro del `<script>` de `public/index.html`.
- WhatsApp de pedidos: constante `WA` en ese mismo script y los links `wa.me/528119070327`.
- La pestaña "Estadísticas" solo funciona dentro de Claude (usa su base de datos); en Render queda oculta.

## Cosas que se pueden ajustar en `public/index.html`

- **Tallas:** constante `SIZES` (calzado y playeras). Borra una categoría de ahí para dejar de pedir talla en ella.
- **Etiquetas:** `NUEVO` (ahora todas las pulseras), `MAS_VENDIDO` y `ULTIMAS` son listas de códigos de producto (por ejemplo `['p14', 'p49']`).
- **Filtros por marca:** lista `BRANDS`. Una marca aparece como botón cuando hay al menos 2 productos de ella.
- **Preguntas frecuentes:** sección `id="faq"`. Revisa que lo de envíos y tiempos corresponda a cómo trabaja el negocio.
- **Lo nuevo:** los 5 productos del mosaico se eligen en la lista `['p81', 'p64', ...]` dentro del script.
- **Bienvenida:** solo sale la primera vez. Para volver a verla agrega `/#intro` a la dirección.
