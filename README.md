# Proyecto 1. De la API a la página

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
| `id` | número | Identificador interno de la API. El lector no lo necesita y no se muestra; solo sirve para nombrar el fichero de la ficha. |
| `name` | texto | El título de la ficha (`h1`), el título de cada elemento del catálogo, el texto del enlace a su ficha y la cabecera de fila en la comparativa. |
| `status` | texto de lista cerrada (`Alive`, `Dead`, `unknown`) | Dato clave que se lee como «Estado: Alive». Sirve para agrupar el catálogo y es una columna de la comparativa. En el formulario son botones de radio. |
| `species` | texto | La categoría del personaje (Human, Alien…). Dato clave en catálogo, ficha y comparativa. |
| `type` | texto (puede venir vacío) | Subtipo de la especie. Solo se muestra en la ficha cuando tiene valor. |
| `gender` | texto de lista cerrada (`Female`, `Male`, `Genderless`, `unknown`) | Dato que se lee como «Género: Male». En el formulario es un desplegable. |
| `origin.name` | texto | El lugar de origen: «Origen: Earth (C-137)». Puede valer `unknown`. |
| `origin.url` | URL (a veces vacía) | Dirección de la localización en la API. No se muestra: apunta fuera del sitio. |
| `location.name` | texto | La última ubicación conocida: «Última ubicación conocida: Citadel of Ricks». |
| `location.url` | URL | Igual que `origin.url`: no se muestra. |
| `image` | URL de una imagen JPEG | La imagen principal del personaje. La he descargado a `assets/img/` y la muestro con texto alternativo y dimensiones; en la ficha va con su pie. |
| `episode[]` | lista de URLs | Cada URL es un episodio en el que aparece. Al lector le importa cuántos son: «Aparece en: 51 episodios». Es la columna numérica de la comparativa. |
| `url` | URL | La dirección del personaje en la API, es decir, la fuente del dato. Se enlaza al final de la ficha. |
| `created` | fecha y hora (ISO 8601) | Cuándo se añadió el registro a la API (no cuándo «nació» el personaje). Se marca con `<time datetime>`. |
 
### Episodio (`/api/episode/{id}`)
 
| Campo del JSON | Tipo | Qué es para el lector |
| --- | --- | --- |
| `name` | texto | El título del episodio. |
| `air_date` | texto con fecha en inglés (`December 2, 2013`) | La fecha de emisión. Al no venir en formato ISO, escribo yo su valor para máquinas en `datetime`. |
| `episode` | texto (código `S01E01`) | La temporada y el número del episodio, que se leen como «Código: S01E01». |
| `characters[]` | lista de URLs | Los personajes que aparecen; para el lector es el número de personajes del episodio. |
| `id`, `url`, `created` | número, URL, fecha y hora | Igual que en el personaje: identificador, fuente y fecha de alta en la API. |
 
### Localización (`/api/location/{id}`)
 
| Campo del JSON | Tipo | Qué es para el lector |
| --- | --- | --- |
| `name` | texto | El nombre del lugar (Earth (C-137), Abadango…). |
| `type` | texto | El tipo de lugar (Planet, Cluster…): «Tipo: Planet». |
| `dimension` | texto | La dimensión a la que pertenece: «Dimensión: Dimension C-137». Puede valer `unknown`. |
| `residents[]` | lista de URLs | Los personajes que viven allí; para el lector es el número de residentes. |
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

En todas las páginas hay un enlace inicial para saltar al contenido, la misma cabecera, navegación y pie.

## 4) Decisiones de marcado

1. **Datos de la ficha: lista de descripción en lugar de tabla o párrafos.** Estado, especie, género, origen… se leen como «nombre: valor», así que uso `<dl>` con `<dt>` y `<dd>`. Dudé con una tabla de dos columnas, pero una tabla sirve para comparar filas y columnas y eso lo reservo para la comparativa.
2. **Campo type vacío.** En casi todos los personajes viene como cadena vacía. Dudé entre mostrar un guion o un texto, pero eso sería inventar contenido, así que el parámetro «Tipo» solo aparece en la ficha cuando hay valor.
3. **Fechas.** `created` viene en ISO 8601, así que uso `<time datetime="2017-11-04T18:48:46.250Z">` con el texto legible en español («4 de noviembre de 2017») dentro. Así la fecha la entienden las personas y las máquinas.
4. **Catálogo: lista de `<article>` agrupada en `<section>`.** Cada personaje podría publicarse por separado y seguiría teniendo sentido, por eso es un `<article>` con su `<h3>`. Dudé con una tabla como la del JSON, pero un catálogo con imagen y enlace se entiende mejor como lista de elementos. Los agrupo por estado.
5. **Formulario: radios y desplegable.** El estado tiene tres opciones cortas y conviene verlas todas a la vez. El género tiene cuatro valores en la API y ocupa menos como `<select>`. Los `value` coinciden con los del JSON y el texto visible está en español.

## 5) Validación (HTML5, validator.w3.org)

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