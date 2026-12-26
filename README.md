# MusicBeat

Landing page en HTML + Sass construida a partir del archivo de Figma «MusicBeat» (Desktop-1440, Tablet-768, Mobile-390 y menús). https://www.figma.com/design/EhAWLhLOAxbR5KTF2NUsjh/MusicBeat?node-id=2-2&p=f&t=UyCi0ZayGiAEi4wW-0

## Compilar el CSS
1. Instala Sass: `npm install -g sass`
2. Compila una vez: `sass scss/main.scss css/style.css`
3. Modo vigilancia: `sass --watch scss/main.scss:css/style.css`
4. Abre `index.html` en el navegador.

## Imágenes
Las de `assets/img/` son marcadores de posición. En Figma, selecciona cada imagen → Exportar (PNG/JPG) y guárdala con el mismo nombre:
`card-1.jpg` … `card-6.jpg`, `festival.jpg`, `avatar-1.jpg` … `avatar-3.jpg`.

## Estructura Sass
- `abstracts/`: `_variables` (tokens de Figma), `_functions` (`space()`, `gutter()`), `_mixins` (`respond`, `focus-ring`, `flex-center`, `stack`).
- `base/`: reset y tipografía.
- `layout/`: contenedor y secciones, header y menú, hero y cartel, información, footer.
- `components/`: botones, badge, tarjeta (incluye la variante Featured), formulario.
