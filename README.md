# hermenegildofoofur.github.io

Página de entrada a los proyectos públicos de esta cuenta. Estática, sin cookies ni analítica.

- **index.html**: la portada, con una tarjeta por proyecto.
- **src/estilos.css**: fuente de Tailwind (tema claro/oscuro, paleta de la casa).
- **assets/tailwind.css**: el CSS compilado que carga la página. `npm run css` lo regenera.
- **assets/fuentes/**: Cuprum y Rajdhani, servidas desde aquí (sin CDN).

## Añadir un proyecto

Se añade una `<article class="caja">` con el mismo esqueleto que las demás: nombre, una
pastilla con la categoría, dos o tres líneas de qué hace y los botones «Abrir la app» (si
tiene una URL pública) y «Código». Después se recompila el CSS (`npm run css`) para que
Tailwind incluya las clases nuevas si las hay.
