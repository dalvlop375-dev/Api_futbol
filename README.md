#Daniel Álvarez López 1DAW A


# Portal de Fútbol · Temporada 2026/2027

## 1. Descripción del proyecto

Este proyecto consiste en una página web dedicada al fútbol, en la que se muestra información sobre equipos, jugadores, partidos, clasificaciones y noticias.

## 2. Tecnologías utilizadas

- HTML5.
- CSS3.
- Git y GitHub.

## 3. Estructura del proyecto

- `index.html`: página principal.
- `catalogo.html`: catálogo de equipos y jugadores.
- `partidos.html`: información de partidos y resultados.
- `clasificacion.html`: tabla de clasificación.
- `noticias.html`: noticias relacionadas con el fútbol.
- `css/styles.css`: hoja de estilos principal.
- `fotos/`: imágenes utilizadas en el proyecto.

## 4. Paleta de colores y tipografías

### Paleta de colores

| Color | Código | Uso |
|---|---|---|
| Turquesa claro | `#afedef` | Cabecera |
| Turquesa | `#92efe7` | Enlaces del menú |
| Fondo oscuro | `#111827` | Fondo de las páginas |
| Gris oscuro | `#1f2937` | Tarjetas y contenidos |
| Gris medio | `#374151` | Encabezados y reseñas |
| Blanco | `#ffffff` | Textos y fondos en modo claro |
| Gris claro | `#cbd5e1` | Textos secundarios |

### Tipografías

- Cabecera: Courier New.
- Texto general: Arial o sans-serif.
- Bienvenida: Gill Sans.

## 5. Diseño responsive

La página se ha adaptado a diferentes tamaños de pantalla mediante consultas `@media`.

Se han establecido dos puntos de ruptura:

- Móviles: hasta 600 píxeles.
- Tablets: entre 601 y 900 píxeles.
- Ordenadores: más de 900 píxeles.

En móviles, el menú se adapta a varias filas, las tarjetas de jugadores y partidos se colocan en vertical y se ajustan los tamaños de los títulos.

En tablets, las tarjetas se distribuyen en dos columnas cuando hay espacio suficiente.

En ordenadores se mantiene la distribución original.

La tabla de clasificación se adapta al ancho disponible en móviles, reduciendo el tamaño de letra y los espacios interiores para facilitar su lectura.

## 6. Capturas de pantalla

Se han realizado capturas para mostrar el diseño de la página en diferentes dispositivos y modos de visualización.

![Vista de ordenador](trabajo_api/fotos/capturas/ordenador.jpg)
![Vista de móvil](trabajo_api/fotos/capturas/movil.jpg)
![Modo claro](trabajo_api/fotos/capturas/claro.jpg)
-![Modo oscuro](trabajo_api/fotos/capturas/oscuro.jpg)

## 7. Validaciones

Se han realizado las siguientes validaciones:

### HTML

Se han validado las cinco páginas del proyecto:

- `index.html`
- `catalogo.html`
- `partidos.html`
- `clasificacion.html`
- `noticias.html`

Validador utilizado: https://validator.w3.org/


![index](trabajo_api/fotos/capturas/html.jpg)
![catalogo](trabajo_api/fotos/capturas/html1.jpg)
![partidos](trabajo_api/fotos/capturas/html2.jpg)
![clasificacion](trabajo_api/fotos/capturas/html4.jpg)
![noticias](trabajo_api/fotos/capturas/html3.jpg)

### CSS

Se ha validado la hoja de estilos principal:

- `css/styles.css`

Validador utilizado: https://jigsaw.w3.org/css-validator/

![css](trabajo_api/fotos/capturas/css.jpg)

## 8. Problemas encontrados y soluciones

Durante el desarrollo y las pruebas de diseño se detectaron varios problemas:

- Se encontraron bloques responsive duplicados. Se eliminaron para evitar reglas repetidas.
- Había dos reglas generales para el elemento `body` con fondos diferentes. Se unificaron.
- El menú de navegación no se distribuía correctamente en móviles. Se modificó su disposición para permitir varias filas.
- Las tarjetas de jugadores y partidos necesitaban adaptarse a pantallas pequeñas. Se ajustó su distribución.
- Los encabezados de la tabla de clasificación no cambiaban correctamente al modo claro. Se añadieron reglas específicas para adaptar sus colores.

## 9. Publicación

La página web está publicada mediante GitHub Pages.

Enlace a la web: [AÑADIR URL DE GITHUB PAGES]
