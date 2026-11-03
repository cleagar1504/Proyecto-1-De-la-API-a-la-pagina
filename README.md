# Proyecto 1. De la API a la página

## 1) API a utilizar

- He elegido una API de [**Rick and Morty**](https://rickandmortyapi.com/), la cual se encuentra en la categoría **Games & Comics** del repositorio Public APIs proporcionado en este proyecto.
- Esta API la mantiene el usuario de GitHub **Axel Fuhrmann**.
- La documentación correspondiente a esta API se encuentra en el siguiente repositorio: https://rickandmortyapi.com/documentation
- Esta API es de **código abierto** y utiliza una **licencia BSD**.
- Para este proyecto he realizado las siguientes peticiones, cuyos json se encuentran en la carpeta `datos/`:
    - <a href="./datos/character_1.json" class="enlace-invisible">character_1.json</a>: https://rickandmortyapi.com/api/character/1
    - <a href="./datos/character_2.json" class="enlace-invisible">character_2.json</a>: https://rickandmortyapi.com/api/character/2
    - <a href="./datos/character_3.json" class="enlace-invisible">character_3.json</a>: https://rickandmortyapi.com/api/character/3
    - <a href="./datos/character_4.json" class="enlace-invisible">character_4.json</a>: https://rickandmortyapi.com/api/character/4
    - <a href="./datos/episode_1.json" class="enlace-invisible">episode_1.json</a>: https://rickandmortyapi.com/api/episode/1
    - <a href="./datos/episode_2.json" class="enlace-invisible">episode_2.json</a>: https://rickandmortyapi.com/api/episode/2
    - <a href="./datos/episode_3.json" class="enlace-invisible">episode_3.json</a>: https://rickandmortyapi.com/api/episode/3
    - <a href="./datos/episode_4.json" class="enlace-invisible">episode_4.json</a>: https://rickandmortyapi.com/api/episode/4
    - <a href="./datos/location_1.json" class="enlace-invisible">location_1.json</a>: https://rickandmortyapi.com/api/location/1
    - <a href="./datos/location_2.json" class="enlace-invisible">location_2.json</a>: https://rickandmortyapi.com/api/location/2
    - <a href="./datos/location_3.json" class="enlace-invisible">location_3.json</a>: https://rickandmortyapi.com/api/location/3
    - <a href="./datos/location_4.json" class="enlace-invisible">location_4.json</a>: https://rickandmortyapi.com/api/location/4

## 2) Tabla de campos

La colección principal del sitio son los **personajes** (`/api/character`). Junto con los **episodios** (`/api/episode`) y las **localizaciones** (`/api/location`), los cuales son datos complementarios que enriquecen sus fichas.

### Personaje (`/api/character/{id}`)
 
| CAMPO DEL JSON | TIPO | QUÉ ES PARA EL LECTOR |
| --- | --- | --- |
| `id` | número | Identificador interno de la API. El lector no lo necesita; solo me sirve para identificar cada elemento del catálogo. |
| `name` | texto | El título de la ficha, el título de cada elemento del catálogo y el texto del enlace a su ficha. |
| `status` | texto de lista cerrada (`Alive`, `Dead`, `unknown`) | Dato clave que se lee como «Estado: Alive» en catálogo y ficha, y columna de la comparativa. En el formulario es un desplegable. |
| `species` | texto | La categoría del personaje (Human, Alien…). Dato clave y criterio para agrupar el catálogo. |
| `type` | texto (puede venir vacío) | Matiz o subtipo de la especie. Solo se muestra cuando tiene valor; en Rick y Morty viene vacío. |
| `gender` | texto de lista cerrada | Dato de la ficha que se lee como «Género: Male». |
| `origin.name` | texto | El lugar de origen: «Origen: Earth (C-137)». Puede valer `unknown`. |
| `origin.url` | URL (a veces vacía) | Dirección de la localización en la API. |
| `location.name` | texto | La última ubicación conocida: «Última ubicación: Citadel of Ricks». |
| `location.url` | URL | Igual que `origin.url`: apunta a la API. |
| `image` | URL de una imagen JPEG | La imagen principal del personaje. La guardo en `assets/img/` y la muestro con su texto alternativo (y con pie en las fichas). |
| `episode[]` | lista de URLs | Cada URL es un episodio en el que aparece. Lo que le importa al lector es cuántos son: «Episodios: 51». Es la columna numérica de la comparativa, con su media y su máximo en la fila de resumen. |
| `url` | URL | La dirección del personaje en la API, es decir, la fuente del dato. |
| `created` | fecha y hora (ISO 8601) | Cuándo se añadió el registro a la API. Se marca como fecha interpretable por máquinas. |
 
### Episodio (`/api/episode/{id}`)
 
| CAMPO DEL JSON | TIPO | QUÉ ES PARA EL LECTOR |
| --- | --- | --- |
| `name` | texto | El título del episodio. |
| `air_date` | texto con fecha en inglés (`December 2, 2013`) | La fecha de emisión. Al no venir en formato ISO, escribo yo su valor para máquinas en `datetime`. |
| `episode` | texto (código `S01E01`) | La temporada y el número del episodio, que se leen como «Código: S01E01». |
| `characters[]` | lista de URLs | Los personajes que aparecen; para el lector es el número de personajes del episodio. |
| `id`, `url`, `created` | número, URL, fecha y hora | Igual que en el personaje: identificador, fuente y fecha de alta en la API. |
 
### Localización (`/api/location/{id}`)
 
| CAMPO DEL JSON | TIPO | QUÉ ES PARA EL LECTOR |
| --- | --- | --- |
| `name` | texto | El nombre del lugar (Earth (C-137), Abadango…). |
| `type` | texto | El tipo de lugar (Planet, Cluster…): «Tipo: Planet». |
| `dimension` | texto | La dimensión a la que pertenece: «Dimensión: Dimension C-137». Puede valer `unknown`. |
| `residents[]` | lista de URLs | Los personajes que viven allí; para el lector es el número de residentes. |
| `id`, `url`, `created` | número, URL, fecha y hora | Igual que en el personaje: identificador, fuente y fecha de alta en la API. |