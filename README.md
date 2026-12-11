# Proyecto 1. De la API a la página

El sitio está publicado con GitHub Pages en: https://github.com/cleagar1504/Proyecto-1-De-la-API-a-la-pagina.git

## 1) API a utilizar

- He elegido una API de [**Rick and Morty**](https://rickandmortyapi.com/), la cual se encuentra en la categoría **Games & Comics** del repositorio Public APIs proporcionado en este proyecto.
- Esta API la mantiene el usuario de GitHub **Axel Fuhrmann**.
- La documentación correspondiente a esta API se encuentra en la siguiente dirección: https://rickandmortyapi.com/documentation
- Es una API de **código abierto** con **licencia BSD**, sin clave de acceso y con HTTPS.
- Para este proyecto he realizado las siguientes peticiones, cuyas respuestas están guardadas en la carpeta `datos/`:
    - [character_1.json](datos/character_1.json): https://rickandmortyapi.com/api/character/1
    - [character_2.json](datos/character_2.json): https://rickandmortyapi.com/api/character/2
    - [character_3.json](datos/character_3.json): https://rickandmortyapi.com/api/character/3
    - [character_4.json](datos/character_4.json): https://rickandmortyapi.com/api/character/4
    - `character_5.json` a `character_12.json`: https://rickandmortyapi.com/api/character/5,6,7,8,9,10,11,12 (una sola petición cuya respuesta he separado en un fichero por personaje)
    - [episode_1.json](datos/episode_1.json) y [episode_2.json](datos/episode_2.json): https://rickandmortyapi.com/api/episode/1 y https://rickandmortyapi.com/api/episode/2
    - [location_1.json](datos/location_1.json) y [location_2.json](datos/location_2.json): https://rickandmortyapi.com/api/location/1 y https://rickandmortyapi.com/api/location/2

## 2) Tabla de campos

La colección principal del sitio son los **personajes** (/api/character). Los **episodios** (/api/episode) y las **localizaciones** (/api/location) son datos complementarios, con ficha propia.

### Personaje (`/api/character/{id}`)
 
| Campo del JSON | Tipo | Qué es para el lector |
| --- | --- | --- |
| `id` | número | Identificador interno de la API. El lector no lo necesita y no se muestra, solo sirve para nombrar el fichero de la ficha. |
| `name` | texto | El título de la ficha (`h1`), el título de cada elemento del catálogo, el texto del enlace a su ficha y la cabecera de fila en la comparativa. |
| `status` | texto de lista cerrada (`Alive`, `Dead`, `unknown`) | Dato clave que se lee como «Estado: Alive». Sirve para agrupar el catálogo y es una columna de la comparativa. En el formulario son botones de radio. |
| `species` | texto | La categoría del personaje (Human, Alien…). Dato clave en catálogo, ficha y comparativa. |
| `type` | texto (puede venir vacío) | Subtipo de la especie. Solo se muestra en la ficha cuando tiene valor. |
| `gender` | texto de lista cerrada (`Female`, `Male`, `Genderless`, `unknown`) | Dato que se lee como «Género: Male». En el formulario es un desplegable. |
| `origin.name` | texto | El lugar de origen: «Origen: Earth (C-137)». Puede valer `unknown`. |
| `origin.url` | URL (a veces vacía) | Dirección de la localización en la API. No se muestra: apunta fuera del sitio. |
| `location.name` | texto | La última ubicación conocida: «Última ubicación conocida: Citadel of Ricks». |
| `location.url` | URL | Igual que `origin.url`: no se muestra. |
| `image` | URL de una imagen JPEG | La imagen principal del personaje. La he descargado a `assets/img/` y la muestro con texto alternativo y dimensiones, en la ficha va con su pie. |
| `episode[]` | lista de URLs | Cada URL es un episodio en el que aparece. Al lector le importa cuántos son: «Aparece en: 51 episodios». Es la columna numérica de la comparativa. |
| `url` | URL | La dirección del personaje en la API, es decir, la fuente del dato. Se enlaza al final de la ficha. |
| `created` | fecha y hora (ISO 8601) | Cuándo se añadió el registro a la API (no cuándo «nació» el personaje). Se marca con `<time datetime>`. |
 
### Episodio (`/api/episode/{id}`)
 
| Campo del JSON | Tipo | Qué es para el lector |
| --- | --- | --- |
| `name` | texto | El título del episodio. |
| `air_date` | texto con fecha en inglés (`December 2, 2013`) | La fecha de emisión. Al no venir en formato ISO, escribo yo su valor para máquinas en `datetime`. |
| `episode` | texto (código `S01E01`) | La temporada y el número del episodio, que se leen como «Código: S01E01». |
| `characters[]` | lista de URLs | Los personajes que aparecen, para el lector es el número de personajes del episodio. |
| `id`, `url`, `created` | número, URL, fecha y hora | Igual que en el personaje: identificador, fuente y fecha de alta en la API. |
 
### Localización (`/api/location/{id}`)
 
| Campo del JSON | Tipo | Qué es para el lector |
| --- | --- | --- |
| `name` | texto | El nombre del lugar (Earth (C-137), Abadango…). |
| `type` | texto | El tipo de lugar (Planet, Cluster…): «Tipo: Planet». |
| `dimension` | texto | La dimensión a la que pertenece: «Dimensión: Dimension C-137». Puede valer `unknown`. |
| `residents[]` | lista de URLs | Los personajes que viven allí, para el lector es el número de residentes. |
| `id`, `url`, `created` | número, URL, fecha y hora | Igual que en el personaje: identificador, fuente y fecha de alta en la API. |

## 3) Qué hay en cada página

- `index.html`: portada. Explica qué es el sitio y de dónde salen los datos, presenta tres personajes destacados con enlace a su ficha e incluye un vídeo musical de la serie.
- `catalogo.html`: los 12 personajes agrupados por estado (vivos, muertos y desconocido), con imagen, estado, especie, género y enlace a su ficha.
- `fichas/character_1.html` … `character_12.html`: una ficha por personaje, todas con la misma plantilla.
- `fichas/episode_1.html` y `episode_2.html`: una ficha por episodio, todas con la misma plantilla.
- `fichas/location_1.html` y `location_2.html`: una ficha por localización, todas con la misma plantilla.
- `comparativa.html`: tabla con los 12 personajes y cuatro datos (estado, especie, género y episodios), con una fila final de media y máximo de episodios.
- `sobre-los-datos.html`: la API, su mantenimiento, licencia y atribución, las peticiones realizadas y un fragmento real de JSON junto al HTML en que se convierte.
- `propuesta.html`: formulario para proponer un personaje nuevo, con campos agrupados, obligatorios marcados con asterisco y validación del navegador. No se envía a ningún servidor.

En todas las páginas hay un enlace inicial para saltar al contenido, la misma cabecera con su navegación y un interruptor de tema claro y oscuro, y el mismo pie.

## 4) Decisiones de marcado

1. **Datos de la ficha: lista de descripción en lugar de tabla o párrafos.** Estado, especie, género, origen… se leen como «nombre: valor», así que uso `<dl>` con `<dt>` y `<dd>`. Dudé con una tabla de dos columnas, pero una tabla sirve para comparar filas y columnas y eso lo reservo para la comparativa.
2. **Campo type vacío.** En casi todos los personajes viene como cadena vacía. Dudé entre mostrar un guion o un texto, pero eso sería inventar contenido, así que el parámetro «Tipo» solo aparece en la ficha cuando hay valor.
3. **Fechas.** `created` viene en ISO 8601, así que uso `<time datetime="2017-11-04T18:48:46.250Z">` con el texto legible en español («4 de noviembre de 2017») dentro. Así la fecha la entienden las personas y las máquinas.
4. **Catálogo: lista de `<article>` agrupada en `<section>`.** Cada personaje podría publicarse por separado y seguiría teniendo sentido, por eso es un `<article>` con su `<h3>`. Dudé con una tabla como la del JSON, pero un catálogo con imagen y enlace se entiende mejor como lista de elementos. Los agrupo por estado.
5. **Formulario: radios y desplegable.** El estado tiene tres opciones cortas y conviene verlas todas a la vez. El género tiene cuatro valores en la API y ocupa menos como `<select>`. Los `value` coinciden con los del JSON y el texto visible está en español.

## 5) Validación del HTML

Resultado de pasar cada página por el validador del W3C:

| Página | Errores | Avisos |
| --- | --- | --- |
| index.html | 0 | 0 |
| catalogo.html | 0 | 0 |
| comparativa.html | 0 | 0 |
| sobre-los-datos.html | 0 | 0 |
| propuesta.html | 0 | 0 |
| fichas/character_1.html … character_12.html | 0 | 0 |
| fichas/episode_1.html y fichas/episode_2.html | 0 | 0 |
| fichas/location_1.html y fichas/location_2.html | 0 | 0 |

## 6) Diseño visual (CSS)

Todo el diseño está en un único fichero, `css/styles.css`, enlazado desde las 21 páginas. No hay estilos escritos dentro del HTML. El fichero está dividido en bloques con un comentario cada uno: variables, modo oscuro, base, enlace de salto y botón de volver arriba, cabecera y menú, interruptor de tema, contenido, tarjetas, tabla comparativa, vídeo y código, formulario, pie de página y puntos de ruptura.

### Paleta

Todos los colores están en variables dentro de `:root` y usan nombres de colores CSS. El modo oscuro no vuelve a escribir ningún estilo: solo cambia el valor de las mismas variables.

| Variable | Modo claro | Modo oscuro | Para qué sirve |
| --- | --- | --- | --- |
| `--fondo` | `white` | `black` | Fondo de la página y de los campos del formulario |
| `--fondo-secundario` | `whitesmoke` | `darkslategray` | Fondo de las tarjetas y del enlace de salto |
| `--texto` | `black` | `whitesmoke` | Color del texto |
| `--borde` | `silver` | `dimgray` | Bordes de tarjetas, tablas, grupos del formulario y cabecera |
| `--borde-campo` | `gray` | `darkgray` | Borde de los campos del formulario |
| `--enlace` | `mediumblue` | `lightskyblue` | Enlaces y anillo de foco del interruptor |
| `--acento` | `darkgreen` | `lightgreen` | Botones, botón de volver arriba y borde de la tarjeta al pasar el ratón |
| `--acento-hover` | `green` | `palegreen` | Botones al pasar el ratón |
| `--sobre-acento` | `white` | `black` | Texto sobre el color de acento |
| `--cabecera-tabla` | `brown` | `maroon` | Fondo de la cabecera de la tabla (con texto `white`) |
| `--error` | `firebrick` | `lightcoral` | Borde de un campo mal rellenado |
| `--correcto` | `green` | `lightgreen` | Borde de un campo bien rellenado |
| `--switch-fondo` | `lightgray` | `dimgray` | Fondo del interruptor de tema |
| `--switch-circulo` | `white` | `black` | Círculo del interruptor de tema |

Los contrastes (calculados con la fórmula de las pautas de accesibilidad WCAG) cumplen el mínimo de 4,5:1 para texto y de 3:1 para bordes y componentes en los dos modos:

| Pareja de colores | Modo claro | Modo oscuro |
| --- | --- | --- |
| Texto sobre el fondo | 21,0 | 19,3 |
| Texto sobre el fondo secundario (tarjetas) | 19,3 | 8,2 |
| Enlaces sobre el fondo | 11,2 | 12,2 |
| Enlaces sobre el fondo secundario | 10,2 | 5,2 |
| Texto del botón sobre el color de acento | 7,4 | 14,8 |
| Texto blanco sobre la cabecera de la tabla | 7,1 | 10,9 |
| Borde de los campos sobre el fondo | 3,9 | 8,9 |
| Color de error sobre el fondo | 6,7 | 8,1 |
| Color de campo correcto sobre el fondo | 5,1 | 14,8 |

### Tipografías

- **Familia:** `--fuente: system-ui, sans-serif`. Uso la letra del sistema del dispositivo: no hay que descargar nada, se ve nativa y es muy legible. Para el código (`pre` y `code`) dejo la letra monoespaciada que trae el navegador.
- **Jerarquía:** los títulos `h1`, `h2` y `h3` mantienen la escala de tamaños del navegador, que ya los distingue claramente. Además van en negrita los pares «nombre: valor» (`dt`), las etiquetas del formulario y las cabeceras de la tabla.
- **Lectura cómoda:** interlineado de 1,6 en todo el cuerpo y párrafos de un máximo de 65 caracteres de ancho.

### Espaciados

Hay cuatro tamaños en variables, medidos en `rem` (1 rem equivale a 16 px en los navegadores por defecto):

| Variable | Valor | Equivale a |
| --- | --- | --- |
| `--espacio-xs` | `0.25rem` | 4 px |
| `--espacio-s` | `0.5rem` | 8 px |
| `--espacio-m` | `1rem` | 16 px |
| `--espacio-l` | `2rem` | 32 px |

Algunos ajustes están en `px` directamente porque no se repiten.

### Nombres de clases

Casi todo se estiliza por etiqueta, porque el HTML ya es semántico y no hacen falta más clases. Las clases que existen son pocas y nombran un componente: `enlace-salto`, `btn-subir`, `switch-tema` y `deslizador` (interruptor de tema), `listas-personajes` (las tarjetas) y `comparativa` (el contenedor de la tabla).

## 7) Diseño adaptable

Diseñé primero para el móvil (360 px) y fui ampliando con `@media (min-width)` en dos puntos de ruptura:

| Ancho | Qué cambia |
| --- | --- |
| Menos de 600 px | Una columna de tarjetas. Cabecera en columna. En las fichas, la imagen va encima de los datos. |
| Desde 600 px | Más margen en la página, tarjetas en 2 columnas y ficha en 2 columnas, imagen a un lado y los datos al otro. |
| Desde 960 px | Cabecera en una sola fila, logotipo a la izquierda y menú a su lado, y tarjetas en 3 columnas. |

- **Imágenes:** `max-width: 100%` y `height: auto`, para que nunca se salgan ni se deformen. El vídeo ocupa el ancho disponible con `aspect-ratio: 16 / 9` y un máximo de 640 px.
- **Código:** los bloques `pre` se desplazan por dentro con `overflow-x: auto`, sin ensanchar la página.
- **`box-sizing: border-box`** en todo, para que el relleno y el borde no sumen ancho a los campos del formulario.

### La tabla comparativa en móvil

La tabla tiene cinco columnas y no cabe en 360 px.
Valoré tres opciones: encoger el texto, convertir cada fila en una tarjeta con CSS y dejar que la tabla se desplace por dentro de su caja.
Elegí la tercera: la tabla va dentro de un `<figure class="comparativa">` con `overflow-x: auto`, y la tabla tiene un ancho mínimo de 34 rem. Así se desplaza **solo la tabla**, no toda la página. El contenedor lleva `tabindex="0"` y `aria-label` para poder desplazarlo con el teclado y que los lectores de pantalla lo anuncien.

## 8) Modo oscuro

- **Automático:** con `@media (prefers-color-scheme: dark)` se cambian los valores de las variables de color según el tema del sistema. La propiedad `color-scheme` hace que también los controles nativos del navegador se vean en el tema correcto.
- **Interruptor:** en la cabecera hay un interruptor que invierte el tema del sistema. Está hecho solo con HTML y CSS (una casilla oculta y el selector `:has(#toggle-tema:checked)`), sin JavaScript.
- **Limitación:** como no hay JavaScript, el interruptor no recuerda la elección al cambiar de página, cada página arranca con el tema del sistema.

## 9) Accesibilidad

Medidas aplicadas:

- Idioma `lang="es"` en todas las páginas, un único `<h1>` y encabezados sin saltar niveles.
- El **enlace «Saltar al contenido»** es lo primero de cada página. Está fuera de la pantalla y aparece al recibir el foco con la tecla Tab.
- Todo se puede recorrer con el teclado. El foco se ve en los enlaces, botones, campos, y en el interruptor, cuya casilla está oculta, con una regla propia.
- La **página actual** del menú lleva `aria-current="page"` y se ve en negrita y subrayada, así que no depende solo del color.
- **Contrastes** suficientes en los dos modos.
- **Imágenes** con texto alternativo y con ancho y alto declarados. El botón de volver arriba y el interruptor de tema tienen nombre accesible.
- **Formulario:** todos los campos tienen su etiqueta, los obligatorios se marcan con asterisco y se explica al principio, y los campos cambian de borde cuando son válidos o inválidos.
- **Tabla:** con `<caption>` y cabeceras con `scope`.

Resultado de pasar el análisis de accesibilidad de Lighthouse por tres páginas del sitio publicado:

| Página | Puntuación de accesibilidad | Problemas que salieron | Qué hice |
| --- | --- | --- | --- |
| `index.html` | [RELLENAR: número] | [RELLENAR: problemas o «ninguno»] | [RELLENAR: qué corregí o «nada que corregir»] |
| `comparativa.html` | [RELLENAR: número] | [RELLENAR: problemas o «ninguno»] | [RELLENAR: qué corregí o «nada que corregir»] |
| `propuesta.html` | [RELLENAR: número] | [RELLENAR: problemas o «ninguno»] | [RELLENAR: qué corregí o «nada que corregir»] |

## 10) Validación del CSS

Resultado de pasar `css/styles.css` por el validador del W3C: 
RELLENAR: número de errores y de avisos. Si el validador marca `:has()`, `:user-valid`, `:user-invalid` o `aspect-ratio`, escribe aquí que son selectores y propiedades recientes que el validador todavía no reconoce y que los navegadores actuales sí soportan.

## 11) Publicación

El sitio está publicado con GitHub Pages en: https://github.com/cleagar1504/Proyecto-1-De-la-API-a-la-pagina.git

## 12) Capturas

Portada en móvil (360 px):

![Portada en móvil con tema claro](./assets/media/movil-claro.png)
![Portada en móvil con tema oscuro](./assets/media/movil-oscuro.png)

Portada en escritorio (1200 px):

![Portada en escritorio con tema claro](./assets/media/escritorio-claro.png)
![Portada en escritorio con tema oscuro](./assets/media/escritorio-oscuro.png)

## 13) Cierre

### Lenguajes y estándares

| Lenguaje | Dónde está en el repositorio | Estándar o versión | Quién lo mantiene |
| --- | --- | --- | --- |
| HTML | Todas las páginas `.html` | HTML Living Standard: es un estándar vivo, sin número de versión. Se indica con `<!DOCTYPE html>`, HTML5. | WHATWG |
| CSS | `css/styles.css` | No tiene una versión única: está dividido en módulos y el W3C publica periódicamente un CSS Snapshot con los módulos estables | CSS Working Group del W3C |
| JSON | Carpeta `datos/` y las respuestas de la API | ECMA-404 y RFC 8259 | Ecma International y el IETF |
| Markdown | `README.md` | CommonMark 0.31.2 como especificación base. GitHub lo muestra con su variante GitHub Flavored Markdown (GFM), basada en CommonMark | La comunidad de CommonMark (John MacFarlane) y GitHub, para GFM |

### HTML de antes y de ahora

**La decisión:** en las fichas, la imagen del personaje y su pie. Hoy se escribe así:

```html
<figure>
    <img src="../assets/img/rick-sanchez.jpeg" alt="Retrato de Rick Sanchez" width="300" height="300">
    <figcaption>Imagen de Rick Sanchez proporcionada por The Rick and Morty API.</figcaption>
</figure>
```

**En HTML 4.01** no existen `<figure>` ni `<figcaption>`. Se habría resuelto con una caja genérica y clases inventadas por quien programa:

```html
<div class="figura">
    <img src="rick-sanchez.jpeg" alt="Retrato de Rick Sanchez" width="300" height="300">
    <p class="figura-pie">Imagen de Rick Sanchez proporcionada por The Rick and Morty API.</p>
</div>
```

**En XHTML 1.0 Strict** sería lo mismo, pero escrito como XML: con su declaración `DOCTYPE` y `xmlns`, todas las etiquetas y atributos en minúscula, los valores entre comillas y las etiquetas vacías cerradas (`<img ... />`):

```html
<div class="figura">
    <img src="rick-sanchez.jpeg" alt="Retrato de Rick Sanchez" width="300" height="300" />
    <p class="figura-pie">Imagen de Rick Sanchez proporcionada por The Rick and Morty API.</p>
</div>
```

**Qué se gana con la forma actual:**

- La relación entre la imagen y su pie la expresa la propia etiqueta, no un nombre de clase que cada autor elige distinto. Los lectores de pantalla y los buscadores la entienden sin necesidad de CSS.
- El código es más corto y no depende de reglas de estilo para tener sentido.
- No hay que cuidar la sintaxis estricta de XML, y aun así el validador del W3C comprueba que está bien escrito.