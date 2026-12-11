# Artina Qhanapa

Web del colectivo de arte Artina Qhanapa (Tacna, Perú): galería de obras, artistas y compra por WhatsApp.

Los datos de las obras están en `datos.json` y las fotos en `obras/`.

## Panel de administración

En `admin.html` (www.artinaqhanapa.com/admin.html) se editan las obras, las artistas, las exposiciones y los datos del colectivo.
Al tocar **Guardar y publicar**, el panel guarda `datos.json` y las fotos en este repositorio con un solo commit, y Cloudflare publica la web en un minuto.
Para entrar se necesita un token de GitHub de grano fino, limitado a este repositorio, con permiso **Contents: Read and write**.

## Artistas invitados

La sección Artistas muestra primero a las artistas del colectivo y debajo una división **Artistas invitados**. En `datos.json` son artistas con `"invitado": true` y se editan en la pestaña **Artistas invitados** del panel (el botón "Pasar al colectivo" / "Pasar a invitados" los cambia de grupo). Sus obras aparecen en Obras y en el filtro por artista, agrupadas como "Artistas invitados".

## Exposiciones virtuales

Cada exposición de `datos.json` (`exposiciones`) aparece en la sección Exposiciones con su estado (próximamente, en curso o finalizada, según las fechas) y abre un catálogo que se hojea. Enlace directo: `#exposicion=<id>`. Los afiches se guardan en `exposiciones/`.

## Agenda cultural de Tacna

`calendario.html` es la agenda de eventos culturales de la ciudad: vista de lista y de mes, filtros por fecha (hoy, fin de semana, 7 días, mes) y por tipo, búsqueda, solo gratis, destacados, ficha con mapa, "Agregar a mi calendario" (Google o .ics), compartir por WhatsApp y enlace directo `calendario.html#evento=<id>`.
Los eventos están en `datos.json` (`eventos`) y se editan en la pestaña **Agenda cultural** del panel; sus imágenes se guardan en `agenda/`. Las exposiciones del colectivo aparecen solas en la agenda.
Mientras `eventos` esté vacío, la agenda muestra `eventos-ejemplo.json` con un aviso de "eventos de ejemplo".

## Responsabilidad social

La sección **Responsabilidad social** (`#responsabilidad`) muestra las visitas y actividades del colectivo con la comunidad (por ejemplo, la visita a la aldea San Pedro): estado (próximamente, próxima visita o realizada, según la fecha), lugar, descripción, botón "Quiero apoyar" por WhatsApp y galería de fotos que se abre en grande.
Los datos están en `datos.json` (`responsabilidad`) y se editan en la pestaña **Responsabilidad social** del panel, donde se pueden subir varias fotos a la vez, ordenarlas y quitarlas; las fotos se guardan en `responsabilidad/`.

## Estadísticas de visitas

La web usa Cloudflare Web Analytics (sin cookies). El código está al final de `index.html` y de `calendario.html` (el panel `admin.html` no se mide). Las estadísticas se ven en dash.cloudflare.com → Web Analytics → artinaqhanapa.com.

## Posicionamiento en Google (SEO)

- Cada página tiene título, descripción, dirección canónica y vista previa para compartir (`marca/compartir.jpg`, 1200 x 630).
- La página principal declara los datos del colectivo para Google (schema.org `Organization`); la agenda genera los datos de cada evento (`Event`) al cargar.
- Las fotos de las obras llevan texto alternativo con título, tipo y artista.
- `robots.txt` deja fuera el panel y el prototipo; `sitemap.xml` lista las páginas públicas. Si se agrega una página nueva, súmala al sitemap.
